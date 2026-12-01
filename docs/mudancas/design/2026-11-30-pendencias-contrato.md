# Design: pendências de contrato em Contratos

**Status:** aceita
**Data:** 2026-11-30

Muda o [calendário de ocupação](2026-10-14-calendario-ocupacao.md) e o painel "Contratos das próximas reservas", entregue em 19/10/2026. As categorias e a consulta (`GET /events/contract-overview`) continuam as mesmas. Nada muda no backend.

## Problema

O calendário passou a carregar duas perguntas: onde há ocupação e qual contrato falta. Em produção, em 30/11/2026, a tela mostrava:

- um botão **Pendências de contratos** com contador no topo do calendário;
- o mesmo ⚠ para Sem contrato, Em preparação, Aguardando assinatura e Revisar vínculo;
- o status de reserva **Pendente** na mesma cor da pendência de contrato;
- um contador de 30 dias acima de uma grade de 21 dias, sem como conferir um pelo outro;
- reservas canceladas ocupando as faixas da grade e empurrando as ativas.

## Decisão

Escolhida pelo Milton em 30/11/2026, entre etapa no chip, painel lateral no calendário e colorir a grade por contrato:

- A pendência de contrato mora em **Contratos**, na aba **Pendências**.
- O contador fica no menu lateral, no item Contratos, e na aba.
- O calendário mostra só ocupação. A etapa do contrato aparece ao abrir a reserva.

## Onde entra

| Tela | Antes | Depois |
| --- | --- | --- |
| Contratos | Abas Modelos e Contratos | Abas Modelos, Contratos e **Pendências** |
| Painel de pendências | `/calendar/contracts`, migalha Calendário | `/contracts/pending`, migalha Dashboard › Contratos › Pendências |
| Menu lateral | Contratos sem número | Contratos com o número de pendências |
| Calendário, topo | Botão Pendências de contratos | Sem o botão |
| Calendário, grade e lista | ⚠ nos eventos com pendência | Sem marcador de contrato |
| Painel da reserva | Ver contrato e Gerar contrato | Etapa do contrato e a próxima ação |

`/calendar/contracts` redireciona para `/contracts/pending` com a mesma query. Link salvo e atalho antigo continuam funcionando.

A aba segue a permissão da área de contratos, a mesma de `/contracts`.

## O que a pessoa faz

### Aba Pendências

A aba tem o painel que já existe, sem mudança de conteúdo:

- contadores por categoria, separados em Pendências e Resolvidas;
- filtros de período, imóvel e categoria, guardados na URL;
- a lista por data de locação, com situação, progresso de assinaturas e a ação de cada reserva;
- a revisão de vínculo quando há mais de um contrato candidato;
- a exportação.

**Ver reserva** continua abrindo o evento no calendário.

### Contador

O número no item Contratos do menu lateral e na aba é o total da consulta padrão do painel: reservas confirmadas com pendência nos próximos 30 dias. É o mesmo número que a aba mostra ao abrir sem filtro.

O número some quando é zero. Também some quando a consulta falha, porque falha não é ausência de pendência.

### Calendário

A grade de ocupação volta a ter uma pergunta só. O evento tem a cor do status da reserva e o título. A legenda mostra Confirmado, Pendente, Bloqueado e Concluído.

Os cancelados saem das faixas. Cada dia com cancelados mostra "×N", e a dica lista os títulos. A caixa **Mostrar cancelados** desenha de novo os cancelados, riscados como hoje. A escolha fica no navegador.

O total de eventos encontrados continua contando todos os eventos do período, inclusive os cancelados.

### Painel da reserva

Em reserva confirmada, o painel do evento ganha a seção **Contrato** acima dos botões. A seção mostra a etapa, na ordem:

1. Criado
2. Revisado pelo cliente
3. Enviado para assinatura, com "N de M assinaturas" quando o progresso estiver sincronizado
4. Assinado

| Situação | A seção mostra | Botão principal |
| --- | --- | --- |
| Sem contrato | "Sem contrato" | Gerar contrato, com a regra de campos obrigatórios de hoje |
| Rascunho | Etapa 1 | Continuar preparação |
| Revisado pelo cliente | Etapa 2 | Enviar para assinatura |
| Enviado para assinatura | Etapa 3 e o progresso | Ver assinaturas |
| Assinado eletronicamente | Etapa 4 | Abrir contrato |
| Concluído administrativamente | "Concluído administrativamente", sem afirmar assinatura eletrônica | Abrir contrato |
| Revisar vínculo | "Revisar vínculo" e as advertências | Revisar contratos, que abre a aba Pendências na reserva |

Os rótulos e destinos são os mesmos da aba Pendências. Com contrato vinculado, **Abrir contrato** aparece como botão secundário quando não é o principal.

## Estados

- **Consultando contratos.** A seção mostra uma linha de carregamento. Os botões do evento não esperam por ela.
- **Falha na consulta.** A seção mostra "Não foi possível verificar o contrato" e **Abrir contrato** quando há vínculo. Nunca mostra Sem contrato por falha.
- **Fora do período consultado.** Reserva passada não é consultada. A seção mostra só **Abrir contrato** quando há vínculo.
- **Evento que não é reserva confirmada.** A seção não aparece.
- **Painel desligado.** Com `REACT_APP_CONTRACT_OVERVIEW=false`, a aba, o contador e a seção somem. O calendário fica como está neste desenho.

## Fora deste desenho

- Mudar categorias, regras de vínculo ou a consulta `contract-overview`.
- Cancelados no calendário do imóvel (mês, semana e dia). Só a grade de ocupação recolhe cancelados.
- Envio de lembrete ao cliente para assinar.
- Contrato no card do celular além do que o painel da reserva já mostra.
