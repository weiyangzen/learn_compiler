# Research: sources/linux/net/netfilter/nft_cmp.c

## Purpose
`nft_cmp.c` implements the nftables `cmp` expression. It compares register data against constant nft data for equality, inequality, and ordering, selects optimized fast forms for common equality cases, and provides flow offload translation for supported comparisons.

## Important APIs/Data Structures
- `struct nft_cmp_expr` stores constant data, source register, length, and comparison operation.
- `nft_cmp_eval()` performs generic `memcmp()`-based comparison and sets `NFT_BREAK` on mismatch.
- `nft_cmp_fast_ops` handles <=32-bit equality/inequality and is inlined by `nf_tables_core.c`.
- `nft_cmp16_fast_ops` handles aligned up-to-16-byte equality/inequality and is also inlined.
- `__nft_cmp_offload()` maps equality comparisons into flow dissector key/mask data.

## Control Flow
`nft_cmp_select_ops()` validates required attributes and operation, initializes data just far enough to know length, and selects fast ops for equality/inequality when the length and source register alignment allow it. Generic init stores data and parsed register. Evaluation returns normally on match and writes `NFT_BREAK` on mismatch. Offload requires equality, source length not exceeding the tracked offload register, optional network-to-host conversion, and a supported flow dissector key.

## Dependencies
The file depends on nftables data/register helpers, nftables core fast-expression structs, flow offload context, flow dissector key layout, and ARP hardware type constants for ingress interface type validation.

## Integration Points
The expression type is registered by core nftables built-ins. Fast ops are recognized directly in `nft_do_chain()`. Offload integrates with `nf_tables_offload.c` rule creation and dependency tracking.

## Risks
Ordering comparisons use raw `memcmp()` ordering over stored data bytes, so callers must provide data in the expected representation. Fast masks are endian-aware for sub-u32 comparisons. Offload rejects non-equality and ingress interface type comparisons that are not Ethernet. `nft_cmp_select_ops()` performs data initialization for selection and relies on normal expression init for final storage.

## Test/Build Signals
Tests should cover all comparison operators, fast selection boundaries, 16-byte aligned fast selection, endian-sensitive sub-u32 masks, dump round-trips, mismatches producing `NFT_BREAK`, and offload acceptance/rejection for supported flow keys.
