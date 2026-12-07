# Lupinha plugin

Connects the Lupinha product search (https://lupinha.com.br) as a remote MCP server: one read-only tool,
`buscar_produtos`, that finds physical products sold on Shopee Brazil and shows them in an interactive carousel
(MCP Apps, `ui://lupinha/carrossel-v4.html`; the OpenAI Apps SDK `openai/outputTemplate` key is also set).

1. No sign-in and no setup: the server is public, read-only and needs no credentials.
2. Requests and results are in Portuguese, for shoppers in Brazil.
3. Results are Lupinha's own search and ranking. No store pays to appear, there are no ads and no sponsored results.
   Store links are affiliate links and every result says so; commission never changes the order.
4. Privacy policy: https://lupinha.com.br/privacidade/ (with a summary in English). Terms: https://lupinha.com.br/termos/.
   Support: https://lupinha.com.br/ajuda/

This repository only holds the plugin manifest (`plugin.json`) and the server address (`mcp.json`). License: MIT.
