# Research: sources/linux/net/netfilter/nft_fib_inet.c

## Purpose
`nft_fib_inet.c` registers the inet-family `fib` expression and dispatches evaluation to IPv4 or IPv6 FIB helpers based on the packet family.

## Important APIs/data structures
It uses `struct nft_fib` private data and shared helpers `nft_fib_init()`, `nft_fib_dump()`, and `nft_fib_validate()`. The main local function is `nft_fib_inet_eval()`.

## Control flow
Evaluation switches on `nft_pf(pkt)`. IPv4 packets call `nft_fib4_eval()` for output interface/name results or `nft_fib4_eval_type()` for address type. IPv6 packets use the corresponding `nft_fib6_*` helpers. Any unexpected family drops the packet by setting `NF_DROP`.

## Dependencies
The file depends on nf_tables inet support and the shared `nft_fib.h` API, including IPv4 and IPv6 backend evaluators.

## Integration points
It registers expression name `fib` for `NFPROTO_INET` with alias `MODULE_ALIAS_NFT_AF_EXPR(1, "fib")`. The ops reuse all generic FIB init/dump/validate logic from `nft_fib.c`.

## Risks
Inet dispatch must match packet family, not table family alone. Unknown or unsupported family drops, which is stricter than netdev's break behavior. Backend availability must match build configuration.

## Test/build signals
Tests should cover inet tables receiving IPv4 and IPv6 packets with OIF, OIFNAME, and ADDRTYPE results. Build should resolve both IPv4 and IPv6 FIB helper symbols and register the inet expression.
