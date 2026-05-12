# Política de Privacidade — Koda

**Última atualização:** 12 de maio de 2026

Esta política descreve como o aplicativo **Koda**, desenvolvido por Douglas Oliveira, coleta, usa e protege seus dados.

Ao usar o Koda, você concorda com esta política.

---

## 1. Quais dados coletamos

### 1.1 Dados de conta (apenas se você criar conta)
- **E-mail** — para autenticação e recuperação de acesso.
- **Nome** — opcional, exibido no seu perfil dentro do app.

Você pode usar o Koda **sem criar conta** (modo offline), apenas com funcionalidades locais e sem o seu progresso ser sincronizado entre dispositivos.

### 1.2 Dados de uso do aplicativo
- **Progresso de aprendizado** — etapas concluídas, pontos de experiência (XP), sequência diária, percentual de acertos por lição.
- **Plano de assinatura ativo** — qual plano você possui (Básico, Pro ou Máx) e datas relacionadas.

> **Como funciona o sync:** se você usar o Koda em modo offline (sem login), todo o seu progresso fica armazenado APENAS no seu aparelho. Ao fazer login posteriormente, esse progresso local é enviado para a nossa nuvem (Supabase) e mesclado com qualquer progresso que já exista vinculado à sua conta (de outro dispositivo, por exemplo). A regra de mesclagem é conservadora — sempre vencem os maiores valores e a união dos conjuntos, para que nada seja perdido.

### 1.3 Dados que ficam APENAS no seu aparelho
- **Foto de perfil** — se você escolher uma foto pelo app, ela é armazenada **somente no cache do seu dispositivo**. Não enviamos sua foto para nossos servidores.
- **Anotações pessoais por lição** — texto que você escreve no recurso "Minhas anotações" fica armazenado localmente.
- **Preferência de tema (claro/escuro)** — local.

### 1.4 Dados de pagamento
Quando você assina um plano pago, o pagamento é processado pelo **Google Play Billing**. **Não recebemos nem armazenamos** dados de cartão de crédito ou meios de pagamento. Apenas recebemos do Google a confirmação de que sua assinatura está ativa.

### 1.5 Dados de diagnóstico e uso anônimo (Firebase)
Para entender como o app é usado e identificar falhas, o Koda integra o **Firebase Analytics** e o **Firebase Crashlytics** (serviços do Google):
- **Eventos de uso anônimos** — quais telas você abriu, quais lições concluiu, sua pontuação por lição, qual idioma escolheu, se viu a tela de planos pagos. Esses eventos não incluem seu nome, e-mail ou foto.
- **Identificador anônimo do dispositivo** — o Firebase gera um ID interno (Firebase Installation ID) por instalação, usado apenas para agregação estatística.
- **Logs de falha (crashes)** — se o app travar, enviamos automaticamente o stack trace, versão do app, modelo do aparelho, versão do Android e quanto de memória estava disponível, para que possamos corrigir o problema.

Esses dados são processados pelo Google em servidores próprios, conforme a [Política de Privacidade do Google](https://policies.google.com/privacy). Não vinculamos eles à sua conta de e-mail.

### 1.6 Permissões solicitadas pelo app
- **Câmera** — apenas para você tirar foto de perfil. A imagem fica no seu dispositivo (item 1.3).
- **Internet / estado da rede** — para sincronizar seu progresso e validar sua assinatura.
- **Cobrança (Google Play Billing)** — para gerenciar assinaturas pagas.

---

## 2. Como usamos seus dados

- **Autenticação** — para reconhecer você ao abrir o app em outro dispositivo.
- **Sincronização** — para que seu progresso continue de onde parou em qualquer aparelho onde você fizer login.
- **Ranking** — sua pontuação aparece em uma tabela de ranking (apenas seu nome de exibição e XP — nunca seu e-mail).
- **Validação de plano** — confirmar a qual plano você tem direito.

**Não usamos seus dados para publicidade.** O Koda não exibe anúncios.

**Não vendemos seus dados.** Nunca.

---

## 3. Onde seus dados ficam armazenados

- **Dados de conta e progresso** — hospedados em servidores do **Supabase** (nosso provedor de banco de dados), com criptografia em trânsito (HTTPS/TLS).
- **Dados de diagnóstico e eventos anônimos** — hospedados em servidores do **Google (Firebase)**, conforme a política do Google.
- **Dados de pagamento** — gerenciados pelo **Google Play** e nunca passam por nossos servidores.

---

## 4. Compartilhamento

Não compartilhamos seus dados pessoais com terceiros, exceto:
- **Supabase** — para hospedagem do banco de dados (processador de dados em nosso nome).
- **Google (Firebase Analytics e Crashlytics)** — para análise de uso anônima e diagnóstico de falhas (item 1.5).
- **Google (Play Billing)** — para processar assinaturas, conforme política do Google Play.
- **Quando exigido por lei** — em resposta a determinação judicial válida.

---

## 5. Retenção e exclusão

Seus dados ficam armazenados enquanto sua conta existir.

Você pode solicitar a **exclusão completa** dos seus dados a qualquer momento enviando um e-mail para o endereço da seção 9. Atendemos a solicitação em até 30 dias.

Após exclusão, dados de cobrança/assinatura podem ser mantidos pelo prazo legal exigido (geralmente 5 anos, conforme legislação fiscal brasileira).

---

## 6. Seus direitos (LGPD)

A Lei Geral de Proteção de Dados (LGPD, Lei nº 13.709/2018) garante a você:

- **Acesso** — saber quais dados temos sobre você.
- **Correção** — atualizar dados incorretos.
- **Exclusão** — apagar seus dados (item 5).
- **Portabilidade** — receber uma cópia dos seus dados.
- **Revogação de consentimento** — interromper o uso dos seus dados.

Para exercer qualquer direito, escreva para o endereço da seção 9.

---

## 7. Crianças e adolescentes

O Koda é destinado a usuários a partir de **13 anos**. Não coletamos intencionalmente dados de crianças menores de 13. Se você é responsável por uma criança menor de 13 que tenha criado conta, escreva para o e-mail da seção 9 e excluiremos os dados.

---

## 8. Mudanças nesta política

Podemos atualizar esta política para refletir mudanças no app ou na legislação. A versão sempre estará disponível nesta mesma URL, e a data no topo será atualizada. Mudanças relevantes serão comunicadas dentro do app.

---

## 9. Contato

Para qualquer questão sobre privacidade, exclusão de dados ou esta política:

**E-mail:** suporte.koda.app@gmail.com

Responsável pelo tratamento de dados (LGPD): Douglas Oliveira

---

*Esta política foi escrita em português brasileiro e é a versão oficial. Traduções podem ser fornecidas como cortesia, mas em caso de divergência prevalece o texto em português.*
