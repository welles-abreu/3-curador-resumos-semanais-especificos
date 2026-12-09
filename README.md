# Curador de Resumos Semanais Específicos (LinkedIn)

Automação em Python para curadoria técnica de notícias sobre **Governança Pública, Orçamento Público, Dados e Inovação no Setor Público**, com geração de conteúdo estruturado via Google Gemini (`google-genai`), publicação automática no LinkedIn, recomendação contextual de livros/recursos e notificação por e-mail.

## Arquitetura

1. **Coleta de Notícias (`feedparser`)**: Busca notícias recentes no Google News RSS conforme a agenda do dia da semana (fuso `America/Sao_Paulo`).
2. **Controle de Memória**: Evita repetição de notícias, imagens e temas utilizando arquivos de histórico versionados no repositório:
   - `historico_noticias.txt`
   - `historico_imagens.txt`
   - `historico_temas_180dias.txt`
3. **Curadoria com IA (`google-genai`)**: Utiliza o modelo `gemini-2.5-flash` com saída estruturada em JSON (`response_schema`) para redigir publicações técnicas, neutras e adaptadas ao formato do dia (ex.: TBT às quintas, Boletim Top 10 aos sábados, Radar de Tendências aos domingos).
4. **Publicação e Notificação**:
   - Publica o artigo no LinkedIn via API REST (`/v2/shares`) com imagem contextual do Unsplash.
   - Envia relatório de execução por e-mail via SMTP Gmail (`smtp.gmail.com:465`).
5. **Orquestração (`GitHub Actions`)**: Executa via `cron` ou `workflow_dispatch` em `.github/workflows/main.yml` e persiste os arquivos de histórico atualizados no repositório.

## GitHub Secrets Obrigatórios

Configure os seguintes segredos em **Settings → Secrets and variables → Actions**:

| Secret | Descrição |
| --- | --- |
| `GEMINI_API_KEY` | Chave de API do Google Gemini |
| `LINKEDIN_ACCESS_TOKEN` | Token OAuth 2.0 do LinkedIn com permissão de publicação (`w_member_social`) |
| `LINKEDIN_URN_ID` | URN do autor no LinkedIn (ex.: `urn:li:person:...`) |
| `EMAIL_REMETENTE` | Endereço Gmail remetente das notificações |
| `EMAIL_DESTINO` | Endereço de e-mail destinatário dos relatórios |
| `SENHA_APP_GMAIL` | Senha de aplicativo do Gmail (App Password) para envio via SMTP |

## Execução Local

1. Clone o repositório e crie um ambiente virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   # ou .venv\Scripts\activate no Windows
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Defina as variáveis de ambiente obrigatórias:
   ```bash
   export GEMINI_API_KEY="sua-chave"
   export LINKEDIN_ACCESS_TOKEN="seu-token"
   export LINKEDIN_URN_ID="urn:li:person:seu-id"
   export EMAIL_REMETENTE="remetente@gmail.com"
   export EMAIL_DESTINO="destino@gmail.com"
   export SENHA_APP_GMAIL="sua-senha-de-app"
   ```
4. Execute o script:
   ```bash
   python curador-resumos-semanais.py
   ```

## Licença

Este projeto está licenciado sob a **Licença MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## Autoria e Contato

- **Autor:** Welles Matias de Abreu (© 2026 — Licença MIT)
- **LinkedIn:** https://www.linkedin.com/in/welles-abreu
