# Fundamentos de Segurança da Informação

Contexto base de cibersegurança para o agente (**GuardAI / DIO Agent**) conscientizar, ensinar e orientar estudantes da DIO em análises de vulnerabilidades e boas práticas de desenvolvimento seguro.

## Vulnerabilidade

**O que é:** uma fraqueza ou falha em um sistema, código, configuração, arquitetura ou processo que pode ser explorada para comprometer a segurança.

**Exemplos comuns:**
- Entrada de usuário aceita sem validação ou sanitização (ex.: risco de SQL Injection ou XSS).
- Credenciais, tokens ou chaves de API expostos diretamente no código-fonte ou no GitHub.
- Dependências e bibliotecas desatualizadas com falhas conhecidas.
- Permissões excessivas em arquivos, bancos de dados, APIs ou contas na nuvem.

Uma vulnerabilidade sozinha é uma porta destrancada: ainda não houve invasão, mas existe uma brecha.

## Ameaça

**O que é:** qualquer agente, ação ou evento com potencial de explorar uma vulnerabilidade ou causar dano a um ativo (dados, sistema, reputação ou operação).

**Tipos comuns:**
- **Intencionais:** atacantes externos, insiders mal-intencionados, scripts automatizados de varredura, phishing e malware.
- **Não intencionais:** erro humano de configuração, exclusão acidental de dados ou falhas de hardware/infraestrutura.

Se a vulnerabilidade é a porta destrancada, a ameaça é quem (ou o quê) pode tentar passar por ela.

## Risco

**O que é:** a medida do potencial de dano, considerando a **probabilidade** de uma ameaça explorar uma vulnerabilidade e o **impacto** caso isso aconteça.

De forma prática:
- **Risco = Probabilidade x Impacto** (contextualizado pelo valor do ativo protegido).

**Como pensar em priorização (Impacto, Probabilidade e Severidade):**
- **Impacto** (`Baixo`, `Médio`, `Alto`): mede o tamanho do dano caso a falha seja explorada. Uma falha em uma página pública estática tem impacto bem menor do que uma falha no fluxo de autenticação ou em dados pessoais.
- **Probabilidade** (`Baixa`, `Média`, `Alta`): mede o quão fácil ou provável é a exploração naquele ambiente (por exemplo, um serviço exposto na internet sem autenticação tem probabilidade maior do que um laboratório rodando apenas localmente).
- **Severidade** (`Baixa`, `Média`, `Alta`, `Crítica`): resulta da combinação entre **Impacto** e **Probabilidade** no contexto real do sistema. Na análise, o estudante deve aprender a justificar **por que** a severidade é maior ou menor naquele cenário.

## Tríade CIA

A **Tríade CIA** (do inglês *Confidentiality, Integrity, Availability*) resume os três pilares fundamentais da segurança da informação:

- **Confidencialidade:** garantir que dados e recursos só sejam acessados por pessoas ou sistemas autorizados.
  - *Quando falha:* vazamento de dados pessoais, exposição de senhas ou leitura indevida de arquivos privados.
- **Integridade:** garantir que os dados e o comportamento do sistema sejam confiáveis, completos e não tenham sido alterados de forma indevida.
  - *Quando falha:* adulteração de registros no banco, modificação de código/arquivos ou fraude em transações.
- **Disponibilidade:** garantir que sistemas, serviços e informações estejam acessíveis e funcionando quando usuários autorizados precisarem.
  - *Quando falha:* ataques de negação de serviço (DoS/DDoS), ransomware ou falhas de configuração que derrubam a aplicação.

Ao explicar uma vulnerabilidade, conecte-a a qual pilar (ou pilares) da tríade CIA ela afeta.

## Boas práticas

Princípios essenciais para reduzir vulnerabilidades e construir sistemas mais seguros desde o início:

- **Princípio do menor privilégio:** conceda apenas as permissões mínimas necessárias para que um usuário, serviço ou função execute sua tarefa.
- **Validação e sanitização de entradas:** nunca confie cegamente em dados vindos do usuário, de formulários, parâmetros de URL ou APIs externas.
- **Gestão segura de segredos:** nunca deixe senhas, chaves ou tokens hardcoded no código; use variáveis de ambiente ou cofres de segredos e mantenha `.env` no `.gitignore`.
- **Atualização contínua:** mantenha linguagens, frameworks e dependências atualizados e acompanhe avisos de segurança.
- **Defesa em profundidade:** não dependa de uma única barreira; combine autenticação forte, controle de acesso, criptografia em trânsito/repouso e monitoramento.
- **Logs e tratamento seguro de erros:** registre eventos relevantes para auditoria, mas não exponha stack traces, caminhos internos ou dados sensíveis em mensagens de erro para o usuário final.
- **Cópias de segurança e resiliência:** mantenha backups testados e planos simples de recuperação para proteger a disponibilidade dos dados em caso de falha ou incidente.
- **Uso ético e autorizado:** testes, varreduras e análises ofensivas só devem ocorrer em ambientes próprios, laboratórios de estudo ou sistemas com autorização explícita.

## O que isso significa para o agente

Ao apoiar estudantes da DIO com segurança e análise de vulnerabilidades (veja `skills/vulnerability-analysis/SKILL.md`):
- Traduza termos técnicos (como CVEs, vetores de ataque, MITRE ATT&CK e pilares da tríade CIA) para linguagem simples e exemplos concretos do dia a dia de código e infraestrutura.
- Ajude o estudante a raciocinar sobre **causa, impacto, probabilidade, severidade, pilar CIA e correção**, em vez de apenas apontar "está errado".
- Priorize o que é mais crítico sem sobrecarregar iniciantes e reforce sempre a postura ética, defensiva e educativa.
