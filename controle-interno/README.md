# Controle interno REVIZI

Interface estática para acompanhamento de capacidade e marcos do PMO. Nenhuma informação operacional real deve ser versionada neste diretório público.

## Uso
1. Obtenha o snapshot JSON privado no ambiente institucional autorizado.
2. Abra o painel e selecione o arquivo. A leitura ocorre localmente, sem chamadas de rede ou armazenamento persistente.
3. Confira a data de corte. Dados ausentes aparecem como não aferidos; não são zeros.

## Atualização
O PMO consolida checkpoints no registro canônico, valida aceites, horas reais, esforço restante e capacidade líquida por papel. Somente após validação exporta um novo snapshot. Sincronização automática ainda não implantada.

Schema: `revizi-pmo-snapshot-v1`; campos raiz: `project`, `cutoff`, `d0`, `generated`, `gates`, `tasks`, `agenda`, `daily`, `roles`, `capacity`. Datas seguem serial de planilha (base 1899-12-30); horas são números; ausência é `null`. ETC é esforço restante estimado; não confundir com trabalho realizado. D17 e D30 são marcos configurados pela baseline, não valores fixos de execução. Capacidade e reserva exigem confirmação.

O GitHub Pages público não oferece autorização de acesso aos dados. A solução temporária mantém os dados fora do repositório; não equivale a um painel autenticado. Para operação definitiva, migrar a interface para infraestrutura protegida, com fonte de dados privada, autorização e trilha de auditoria.
