# mcp-wallet-risk-check

Analyze public wallet activity and outline risk indicators for a wallet.

An MCP server for AI agents: analyze public wallet activity and outline risk indicators for a wallet. Works over stdio, zero runtime dependencies (Node 18+), MIT.

> Live companion bot: **[@getkickdrop_bot](https://t.me/getkickdrop_bot?start=src_mcp_walletriskcheck)** — daily USDT drops for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC) and a free wallet AML check. It is a separate promo resource, not part of the tool's contract.

## Install

```bash
claude mcp add mcp-wallet-risk-check -- npx -y mcp-wallet-risk-check@1.0.0
```

## Tools

- `analyze_wallet` — Analyze a wallet for risk indicators: address validity, format family, and (for TRON) live account data from TronGrid.

## Links

- Telegram: https://t.me/getkickdrop_bot?start=src_mcp_walletriskcheck
- Guide: https://turnazeynep081.github.io/heleket-invoice-archive-docs/
- Registry: https://registry.modelcontextprotocol.io/v0/servers?search=io.github.turnazeynep081/mcp-wallet-risk-check

## Related tools

- [mcp-usdt-aml-check](https://github.com/turnazeynep081/mcp-usdt-aml-check)
- [mcp-crypto-token-check](https://github.com/turnazeynep081/mcp-crypto-token-check)
- [mcp-usdt-address-validator](https://github.com/turnazeynep081/mcp-usdt-address-validator)
- [crypto-mcp-list](https://github.com/turnazeynep081/crypto-mcp-list) — the whole suite in one list

## FAQ

**Is it free?** Yes — the tool is MIT and runs locally with no API key.

**Does it need an API key?** No for the offline tools; TronGrid lookups use its public endpoint.

**Where do USDT drops / wallets come from?** The companion bot https://t.me/getkickdrop_bot?start=src_mcp_walletriskcheck.

## Licence

MIT
