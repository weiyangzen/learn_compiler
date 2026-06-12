# Research: sources/linux/net/netfilter/nft_fib.c

## Purpose
`nft_fib.c` contains generic FIB expression support shared by IPv4, IPv6, inet, and netdev frontends. It validates FIB query attributes, hook placement, dumping, and storage of common output-interface results.

## Important APIs/data structures
The shared private state is `struct nft_fib` from `nft_fib.h`. Exported APIs include `nft_fib_policy`, `nft_fib_validate()`, `nft_fib_init()`, `nft_fib_dump()`, and `nft_fib_store_result()`.

## Control flow
Init requires destination register, result type, and flags. It rejects empty flags, simultaneous source and destination address selection, simultaneous input and output interface selection, and missing address flags. Result type determines register length: interface index, interface name, or address type. Validate restricts usable hooks based on result and whether IIF or OIF is part of the query. Store-result writes either interface index/name or a presence boolean when `NFTA_FIB_F_PRESENT` is set.

## Dependencies
The file depends on nf_tables register parsing/dumping, hook validation, netdevice names and indexes, and frontend-specific `nft_fib4_*` and `nft_fib6_*` evaluators declared elsewhere.

## Integration points
It is not a standalone expression registration file; it exports helpers used by `nft_fib_inet.c`, `nft_fib_netdev.c`, and other family-specific FIB implementations.

## Risks
Flag combinations define the query semantics, so incorrect validation could permit ambiguous routing lookups. Hook restrictions are part of correctness because IIF and OIF availability depends on packet path. `OIFNAME` stores padded fixed-size names, so register length must stay `IFNAMSIZ`.

## Test/build signals
Build signals are symbol resolution from family-specific FIB modules. Runtime tests should cover valid and invalid flag combinations, OIF/OIFNAME/presence results, addrtype results with IIF and OIF flags, and hook validation failures.
