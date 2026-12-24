# ExportPlanning

Dati e analisi su commercio estero, mercati e paesi per pianificare l'export,
direttamente nella tua chat. Il plugin collega l'assistente al server MCP di
[ExportPlanning](https://v5.exportplanning.com/) e aggiunge una skill che spiega
come usarne gli strumenti.

## Installazione

Cerca **ExportPlanning** nella directory dei plugin di Claude o di ChatGPT e
installalo. In Claude Code puoi installarlo anche direttamente da GitHub:

```
/plugin install exportplanning --marketplace tecnici-studiabo/exportplanning-claude-plugin
```

## Cosa puoi chiedere

- Quanto esporta l'Italia di macchinari in Germania?
- Quali dataset del portale ExportPlanning posso consultare?
- Com'è andato l'export italiano di vino negli Stati Uniti negli ultimi anni?

## Strumenti

- `search_products`: cerca i prodotti del catalogo per nome o codice doganale.
- `list_datasets`, `search_codes`, `get_series`: scelgono il dataset, trovano
  serie e filtri e leggono i dati.
- `search_magazine`, `get_article`: cercano e leggono gli articoli del Magazine.
- `get_favorites`: legge i prodotti preferiti dell'utente.

## Configurazione

Non serve installare nulla: il plugin si collega a
`https://v5.exportplanning.com/mcp`. I dati liberi sono consultabili senza
account. Per i dataset del tuo abbonamento collega il tuo account ExportPlanning
quando l'assistente te lo chiede (accesso OAuth in sola lettura).

## Privacy

Informativa privacy: https://www.studiabo.it/PrivacyPlugin.html

## Licenza

GPL-3.0, vedi [LICENSE](LICENSE). Sviluppato da Studiabo SRL.
