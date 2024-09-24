![image](https://github.com/user-attachments/assets/73bbd80b-e204-471e-90a6-c1e33964d1d5)

| Identificação | 1. Realizar cadastro do cliente |
| ---------------- | ------------------------------ |
| *Função* | Realização do cadastro do usuário no Home Broker |
| *Atores* | Usuário |
| *Pré-Condição* | - |
| *Pós-Condição* | Armazenar dados pessoais do usuário, concedendo a conta criada acesso ao aplicativo |
| *Fluxo Principal* | 1p. Usuário solicita cadastro no app como cliente<br>2p. O sistema requisita os dados do cliente (Nome, CPF, e-mail, senha e confirmar senha)<br>3p. O cliente insere as informações requisitadas <br>4p. O sistema faz a validação dos dados do cliente e os armazena<br>5p. Liberação de cadastro após conferência do Documentação |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. O cliente não finaliza o preenchimento dos dados corretamente<br>2e. O sistema informa que os dados não foram preenchidos corretamente<br>3e. O cliente corrige os dados preenchidos de forma errada<br>4e. Retorna ao passo 4p do Fluxo Principal<br><br>5e. O cliente não finaliza o preenchimento de todas as etapas de cadastro<br>6e. O sistema informa que nem todos os dados necessários foram preenchidos<br>7e. Retorna ao passo 2p do Fluxo Principal |

| Identificação | 2. Realizar login no sistema |
| ---------------- | ------------------------------ |
| *Função* | Realização do login do usuário no Home Broker |
| *Atores* | Usuário |
| *Pré-Condição* | Usuário deve possuir uma conta cadastrada |
| *Pós-Condição* | Acesso a conta pessoal do usuário e a aplicação |
| *Fluxo Principal* | 1p. O usuário acessa a página de login do app<br>2p. O sistema requisita e-mail e senha<br>3p. O usuário fornece as informações requisitadas<br>4p. O sistema faz a verificação dos dados fornecidos e concede acesso ao usuário|
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. Bloquear acesso do usuário após n tentativas de acesso sem sucesso preenchidos<br>2e. Retorna ao fluxo principal 2p<br><br>3e. Permitir usuário recuperar senha por e-mail após identificação<br>4e. Usuário fornece o e-mail<br>5e. O Sistema envia um e-mail de recuperação de senha<br>6e. Retorna ao fluxo principal 2p<br><br>7e. Alterar Senha de usuário pelo próprio ou pela área de suporte<br>8e. Sistema pede para que o usuário forneça a nova senha e a confirme<br>9e. Usuário fornece a nova senha e a confirma<br>10e. Sistema atualiza a senha do usuário<br>11e. Retorna ao fluxo principal 2p<br><br>12e. Permitir modificação no cadastro<br>13e. Usuário escolhe as modificações que deseja fazer em seu cadastro <br>14e. Usuário realiza as alterações<br>15e. Sistema atualiza as alterações feitas pelo usuário.<br>16e. Retorna ao fluxo principal 2p<br>17e. Enviar alerta por SMS ou e-mail quando acesso for bloqueado por excesso de tentativas|

| Identificação | 3. Visualizar guia do iniciante  |
| ---------------- | ------------------------------ |
| *Função* | Fornece um guia aos usuários novos para que eles aprendam a utilizar a plataforma |
| *Atores* | Usuário novo |
| *Pré-Condição* | Estar logado  |
| *Pós-Condição* | Acesso ao guia |
| *Fluxo Principal* | 1p. Usuário acessa o guia de iniciante<br>2p. Sistema fornece textos e vídeos explicando o funcionamento básico da plataforma.|
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |

| Identificação | 4. Verificação de ações |
| ---------------- | ------------------------------ |
| *Função* | Permite acesso as ações de compra e venda |
| *Atores* | Usuário e API da B3 |
| *Pré-Condição* | Estar logado  |
| *Pós-Condição* | Acesso as informações de ações de compra e venda |
| *Fluxo Principal* | 1p. API da B3 envia os dados atuais das ações<br>2p. Apresenta gráficos de intraday e histórico das ações<br>3p. Usuário seleciona a ação desejada<br>4p. O gráfico apresenta valor atual, abertura, fechamento anterior, máximo, mínimo |
| *Fluxo Alternativo* | 1a. Botão de "negócio rápido"<br>2a. Apresenta gráficos de intraday e histórico das ações<br>3a. Retorna ao fluxo principal 3p |
| *Fluxo de Exceção* | - |

| Identificação | 5. Simulação de negócios (compra / venda) |
| ---------------- | ------------------------------ |
| *Função* | Simular compra e venda de ações |
| *Atores* | Usuário |
| *Pré-Condição* | Estar logado |
| *Pós-Condição* | Possibilidade de simular negócios de compra e venda |
| *Fluxo Principal* | 1a. Cria um ambiente de simulação de negócios<br>2a. Possui todas as funções presentes em “6. Solicitar ordens de compra” e “7. Solicitar ordens de venda”<br> 3a. Após a finalização, é possível ir até “6. Solicitar ordens de compra” ou “7. Solicitar ordens de venda” e solicitar OCs ou OVs de verdade|
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |

| Identificação | 6. Solicitar ordens de compra  |
| ---------------- | ------------------------------ |
| *Função* | Solicitar ordem de compra (OC) |
| *Atores* | Usuário |
| *Pré-Condição* | Ter escolhido uma ação e ter saldo  |
| *Pós-Condição* | Solicitação de ordens de compra |
| *Fluxo Principal* | 1p. Usuário realiza o envio de ordens de compra (OC)<br>2p. Usuário realiza consulta de status da OC<br>3p. Usuário consulta histórico de OC<br>4p. Usuário solicita OC a mercado |
| *Fluxo Alternativo* | 1a. O Sistema desenvolve "sugestões" de compra personalizada<br>2a. Usuário solicita OC por quantidade de ações ou por valor financeiro<br>3a. Usuário visualizar OC relacionadas a ação selecionada<br>4a. Usuário realiza envio de OC com gatilho<br>5a. Usuário realiza compra de ação fracionado/lote automaticamente<br>6a. O sistema emitir aviso caso cliente esteja negociando no mercado fracionário<br>7a. Retorna ao fluxo principal 2p |
| *Fluxo de Exceção* | - |

| Identificação | 7. Solicitar ordens de venda |
| ---------------- | ------------------------------ |
| *Função* | Solicitar ordem de venda (OV) |
| *Atores* | Usuário |
| *Pré-Condição* | Ter ações disponíveis para venda |
| *Pós-Condição* | Solicitação de ordens de venda |
| *Fluxo Principal* | 1p. Usuário realiza o envio de ordens de venda (OV)<br>2p. Usuário realiza consulta de status da OV<br>3p. Usuário consulta histórico de OV<br>4p. Usuário solicita OV a mercado |
| *Fluxo Alternativo* | 1a. O Sistema desenvolve "sugestões" de venda personalizada<br>2a. Usuário solicita OV por quantidade de ações ou por valor financeiro<br>3a. Usuário visualizar OV relacionadas a ação selecionada<br>4a. Usuário realiza envio de OV com gatilho<br>5a. Usuário realiza venda de ação fracionado/lote automaticamente<br>6a. O sistema emitir aviso caso cliente esteja negociando no mercado fracionário<br>7a. Retorna ao fluxo principal 2p |
| *Fluxo de Exceção* | - |

| Identificação | 8. Visualizar carteira de ações |
| ---------------- | ------------------------------ |
| *Função* | Visualização da carteira de ações do usuário |
| *Atores* | Usuário |
| *Pré-Condição* | Estar logado |
| *Pós-Condição* | Acesso a carteira de ações |
| *Fluxo Principal* | 1p. Usuário solicita visualização de ações na carteira.<br>2p. Usuário recebe a lista de ações em sua carteira |
| *Fluxo Alternativo* | 1a. Usuário realiza cotação das ações em carteira<br> 2a. Usuário personaliza a visualização de cotações <br/> 3a. Usuário consegue agrupar ações na carteira<br>4a. Usuário realiza criação de grupos de ação|
| *Fluxo de Exceção* | 1e. O usuário não ter realizado nenhuma compra ou venda de ações<br>2e. Retorna a “4. Verificação de ações” |

| Identificação | 9. Visualizar resultados |
| ---------------- | ------------------------------ |
| *Função* | Mostrar os resultados obtidos das compras e vendas do usuário |
| *Atores* | Usuário |
| *Pré-Condição* | Ter realizado alguma compra e/ou venda de ações |
| *Pós-Condição* | Acesso aos resultados das OC(s)/OV(s) |
| *Fluxo Principal* | 1p. Sistema exibe as maiores altas e maiores baixas<br> 2p. Usuário visualizar "Extrato" das ações com todas os negócios realizados com ela em um determinado período |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |
