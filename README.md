<div align="center">

# ZEVECTRA

**Programmable liquidity infrastructure**

Capital reservation · Dynamic allocation · Commitment verification

[Website](https://zevectra.com) · [X / ZevectraTech](https://x.com/ZevectraTech) · [Developer documentation](https://github.com/tryzevectradevs/zevectra-docs)

Elysium ecosystem · Developer Preview

</div>

---

## Liquidity on your terms

Zevectra explores a programmable approach to liquidity capacity: defining capital commitments, reserving capacity for a specified duration, and verifying the resulting accounting state.

Our developer preview brings together a simulation engine, developer SDK, HTTP API, MCP integration and experimental EVM infrastructure.

## Architecture

```mermaid
flowchart TD
    D[Developers] --> S[Zevectra SDK]
    A[AI agents] --> M[MCP server]
    M --> S
    S --> H[HTTP API]
    H --> C[Simulation engine]
    L[EVM capacity ledger prototype] --> I[Read-only indexer]
    I -. Optional verified reads .-> M
```

The simulation stack and on-chain prototype are intentionally separate. The latter requires a verified deployment and explicit network configuration.

## Developer repositories

| Repository | Purpose |
| --- | --- |
| [ZEVECTRA](https://github.com/tryzevectradevs/ZEVECTRA) | Public website and interactive product demonstration |
| [zevectra-core](https://github.com/tryzevectradevs/zevectra-core) | Liquidity reservation engine, accounting and lifecycle management |
| [zevectra-contracts](https://github.com/tryzevectradevs/zevectra-contracts) | Experimental Solidity capacity ledger and Foundry tests |
| [zevectra-sdk](https://github.com/tryzevectradevs/zevectra-sdk) | JavaScript client with TypeScript declarations |
| [zevectra-api](https://github.com/tryzevectradevs/zevectra-api) | Simulation HTTP API, authentication and OpenAPI reference |
| [zevectra-mcp](https://github.com/tryzevectradevs/zevectra-mcp) | Model Context Protocol tools for developers and AI agents |
| [zevectra-indexer](https://github.com/tryzevectradevs/zevectra-indexer) | EVM event indexing, verified ledger reads and reconciliation |
| [zevectra-docs](https://github.com/tryzevectradevs/zevectra-docs) | Architecture, integration guides and security boundaries |
| [zevectra-examples](https://github.com/tryzevectradevs/zevectra-examples) | Executable local integration examples |

## Start building

Use Node.js 22 or newer (22.13+ for the SQLite indexer) and Git to explore the local simulation.

```bash
git clone https://github.com/tryzevectradevs/zevectra-api.git
cd zevectra-api
npm install
npm test
npm start
```

The API defaults to `http://127.0.0.1:8787`. Explore the [SDK](https://github.com/tryzevectradevs/zevectra-sdk), [MCP configuration](https://github.com/tryzevectradevs/zevectra-mcp) and [quickstart](https://github.com/tryzevectradevs/zevectra-docs/blob/main/quickstart.md) for integration details.

## Development status

- Local simulation and developer integrations are available as source code.
- EVM contracts are experimental and unaudited.
- On-chain readers require independently verified network and ledger configuration.
- No live protocol deployment, custody of assets or real settlement is claimed.

Target ecosystem: **Elysium**. Token symbol: **$ZEV**. Token availability and infrastructure readiness are separate milestones.

---

<div align="center">

**Zevectra** · [zevectra.com](https://zevectra.com)

</div>
