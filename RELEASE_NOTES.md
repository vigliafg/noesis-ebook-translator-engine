# Noesis Ebook Translator Engine 2.6.0

Edizione **CLI + TUI** del motore di
[Noesis Ebook Translator](https://github.com/vigliafg/noesis-ebook-translator),
utilizzabile anche come **tool agentico** via **MCP (stdio)** e **CLI JSON**.

La `2.6.0` allinea il motore al desktop `0.11.0` e corregge i problemi emersi da
un run reale su OpenRouter con `openai/gpt-oss-120b` (EN→IT, `--batch`). Il
livello agenti (MCP, CLI JSON, job) resta invariato.

## Correzioni principali

### Reasoning obbligatorio

Alcuni endpoint rifiutano `reasoning: {"enabled": false}` con HTTP 400
("Reasoning is mandatory for this endpoint and cannot be disabled"). Per i
modelli interessati (`gpt-oss`, `o1`, `deepseek-reasoner` su OpenRouter) il
motore invia `{"effort": "low"}`; gli altri continuano a ricevere il disable.
La correzione vale per **batching**, **via per-segmento**, **judge di qualità** e
**analisi del genere**: prima ogni chiamata di una run con gpt-oss falliva.

### Batch paralleli anche da CLI e agenti

`translate_epub` applica ora `translate_parallel` (default **8**) anche alle run
headless, che prima restavano ferme a un batch alla volta. Un
`concurrency_limit` per-engine esplicito e la modalità **sequenziale** hanno la
precedenza.

### Testo dentro i link tradotto

Il testo di un `<a>` non è più invisibile al motore:

- titoli di capitolo (`<h2><a>…</a></h2>`), indice stampato e cross-reference
  vengono tradotti **mantenendo il tag e l'`href`**;
- numeri di pagina, URL ed email restano invariati;
- se il modello perde la coppia di placeholder apertura/chiusura, l'elemento
  resta in lingua originale invece di produrre XHTML non valido.

Il prompt degli engine LLM chiede esplicitamente di conservare i placeholder
`{{id_…}}`.

## Compatibilità

- Flag, output JSON/MCP e formato degli eventi restano invariati.
- Configurazione e cache esistenti restano valide; i segmenti già tradotti non
  vengono ritradotti.
- Le run `--batch` rispettano `translate_parallel`; per forzare un batch alla
  volta usare la modalità sequenziale o un `concurrency_limit` per-engine.
- Python 3.10+; nessuna dipendenza runtime aggiuntiva (il server MCP usa solo la
  libreria standard).

## Test

- **88 test** della CLI/generato (2 skip condizionali), inclusa la parity
  byte-identica con il desktop.
- **436 test** nel repo desktop (1 skip), con nuovi casi per reasoning
  obbligatorio, applicazione di `translate_parallel` e link con placeholder.

## Asset

| Piattaforma | File |
| --- | --- |
| Windows x64 | `noesis-ebook-translator-engine-windows-x64.exe` |
| Windows x64 (installer) | `noesis-ebook-translator-engine-windows-x64-setup.exe` |
| Linux x86_64 | `noesis-ebook-translator-engine-x86_64.AppImage` |
| macOS x86_64 | `noesis-ebook-translator-engine-macos-x64.dmg` |
| macOS arm64 | `noesis-ebook-translator-engine-macos-arm64.dmg` |
| Integrità | `SHA256SUMS.txt` |

## Verifica

```bash
sha256sum -c SHA256SUMS.txt
./noesis-ebook-translator-engine --version     # v2.6.0
./noesis-ebook-translator-engine --describe    # manifest agenti/MCP
./noesis-ebook-translator-engine --mcp --help
```

Handshake MCP manuale:

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | ./noesis-ebook-translator-engine --mcp --root .
```

Configurazione client (Claude Desktop, Cursor, OpenCode) e guida completa in
[`docs/agenti-mcp-cli.md`](https://github.com/vigliafg/noesis-ebook-translator-engine/blob/v2.6.0/docs/agenti-mcp-cli.md).

## Requisiti

- Windows 10+, macOS 12+, oppure Linux x86_64.
- I motori LLM richiedono una chiave API (BYOK).
- Nessun runtime aggiuntivo per MCP: `--mcp` è nel binario.

Vedi il [README](https://github.com/vigliafg/noesis-ebook-translator-engine#readme)
per l'elenco completo delle opzioni, dei motori e dei workflow.
