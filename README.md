# Cadastro Web

Sistema simples de cadastro com **Next.js**, **Supabase Auth** e controle de acesso por perfil.

## Funcionalidades

- **Cadastro** e **login** de membros
- **Membros**: veem apenas os próprios pagamentos
- **Administradores**: veem todos os membros, pagamentos recentes e **registram pagamentos** pelo formulário
- **RLS** no Supabase garante isolamento dos dados no banco

## Configuração do Supabase

1. Crie um projeto em [supabase.com](https://supabase.com).
2. Em **Project Settings → API Keys** (ou **Connect** no dashboard), copie:
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **Chave pública** — use **uma** das opções abaixo (copie a chave **inteira**, com o botão Copy):
     - **Publishable** (`sb_publishable_...`, ~50+ caracteres) → `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
     - **Legacy anon** (JWT longo começando com `eyJ...`) → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
3. Crie `.env.local` na raiz. Exemplo:

```env
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

> Se aparecer **Invalid API key**, a chave foi cortada ao colar ou é do tipo errado. A publishable deve ter dezenas de caracteres após `sb_publishable_`; a anon é um JWT muito longo.
4. No **SQL Editor**, execute o arquivo `supabase/schema.sql` inteiro.
5. Em **Authentication → URL Configuration**, adicione:
   - Site URL: `http://localhost:3000`
   - Redirect URLs: `http://localhost:3000/auth/callback`
6. Se usar confirmação de e-mail, desative temporariamente em **Authentication → Providers → Email** para testes locais, ou confirme o e-mail pelo painel.

### Primeiro administrador

Após o primeiro cadastro, promova seu usuário no SQL Editor:

```sql
update public.profiles
set role = 'admin'
where email = 'seu-email@exemplo.com';
```

### Política de inserção (se o banco já existia)

Se você criou o banco antes desta versão, execute também `supabase/migration-admin-insert-payments.sql` no SQL Editor.

### Registrar pagamentos

Como **admin**, acesse **Registrar pagamento** no menu ou `/admin/pagamentos/novo`. Escolha o membro, valor, data e descrição opcional.

Para produção com gateway (Stripe, Mercado Pago, etc.), use webhooks ou Edge Functions gravando em `payments` — o formulário manual continua útil para ajustes.

## Rodar localmente

```bash
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000).

## Estrutura

| Rota | Quem acessa |
|------|-------------|
| `/` | Público (redireciona se logado) |
| `/cadastro`, `/login` | Público |
| `/pagamentos` | Membros e admins |
| `/admin/membros` | Apenas admins |
| `/admin/pagamentos/novo` | Apenas admins (formulário) |

## Deploy na web (produção)

O **Supabase** (banco + auth) já fica na nuvem. Você só publica o **Next.js** (frontend).

### Recomendado: Vercel (grátis para projetos pessoais)

1. **Suba o código para o GitHub**
   - Crie um repositório em [github.com/new](https://github.com/new)
   - No projeto, envie o código (GitHub Desktop ou `git init`, `git add .`, `git commit`, `git push`)

2. **Conecte na Vercel**
   - [vercel.com](https://vercel.com) → **Add New → Project**
   - Importe o repositório `cadastro-web`
   - Framework: **Next.js** (detectado automaticamente)
   - **Environment Variables** (igual ao `.env.local`):
     - `NEXT_PUBLIC_SUPABASE_URL`
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY` **ou** `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
   - **Deploy**

3. **Ajuste o Supabase para produção**
   - Copie a URL da Vercel (ex.: `https://cadastro-web.vercel.app`)
   - No Supabase: **Authentication → URL Configuration**
     - **Site URL:** `https://cadastro-web.vercel.app`
     - **Redirect URLs:** adicione  
       `https://cadastro-web.vercel.app/auth/callback`  
       (mantenha `http://localhost:3000/auth/callback` se ainda for desenvolver localmente)

4. **Confirme o banco**
   - Se ainda não rodou, execute `supabase/schema.sql` no SQL Editor (vale para produção também — é o mesmo projeto Supabase).

5. **Teste**
   - Abra a URL da Vercel → cadastro → login → pagamentos

### Domínio próprio (opcional)

Na Vercel: **Project → Settings → Domains** → adicione `www.seusite.com.br` e siga o DNS do registrador (Registro.br, Cloudflare, etc.). Atualize também **Site URL** e **Redirect URLs** no Supabase com o domínio novo.

### Hostinger

**Sim, funciona**, mas não no plano básico só de PHP/site estático. É preciso um destes:

- **Hospedagem Business** ou **Cloud** com **Node.js Web Apps** (no hPanel), ou  
- **VPS** (você instala Node, PM2 e Nginx)

No hPanel: **Websites → Add Website → Node.js Apps → Import Git Repository**

| Campo | Valor |
|--------|--------|
| Install | `npm ci` ou `npm install` |
| Build | `npm run build` |
| Start | `npm run start -- -p $PORT` |
| Node | 20 |

Variáveis de ambiente (painel Hostinger, antes do deploy):

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` ou `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`

No Supabase, use a URL final da Hostinger em **Site URL** e **Redirect URLs** (`https://seudominio.com/auth/callback`).

Guia oficial: [Deploy Node.js na Hostinger](https://www.hostinger.com/support/how-to-deploy-a-nodejs-website-in-hostinger/)

### Outras hospedagens

| Serviço | Observação |
|---------|------------|
| [Netlify](https://netlify.com) | Suporta Next.js; configure as mesmas env vars |
| [Railway](https://railway.app) | `npm run build` + `npm run start` |
| VPS (DigitalOcean, etc.) | Node 20+, `npm run build`, PM2 com `npm run start` na porta 3000 |

Em qualquer host, as variáveis `NEXT_PUBLIC_*` precisam estar definidas **antes** do build.
