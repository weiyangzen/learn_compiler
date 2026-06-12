# Research: sources/linux/net/netfilter/nft_numgen.c

## Purpose
`nft_numgen.c` implements the `numgen` expression, generating bounded 32-bit values either incrementally or randomly.

## Important APIs/data structures
Private structures are `struct nft_ng_inc` and `struct nft_ng_random`. Key functions are `nft_ng_inc_gen()`, `nft_ng_inc_eval()`, `nft_ng_random_gen()`, `nft_ng_random_eval()`, and `nft_ng_select_ops()`.

## Control flow
The select path requires destination register, modulus, and type, choosing incremental or random ops. Incremental init parses offset/modulus, rejects zero modulus and overflowed ranges, allocates an atomic counter, seeds it to `modulus - 1`, and validates destination storage. Incremental eval atomically advances counter with cmpxchg and stores counter plus offset. Random eval scales `get_random_u32()` by modulus and adds offset.

## Dependencies
The file depends on nf_tables register helpers, atomic operations, random number generation, and reciprocal scaling.

## Integration points
It registers expression name `numgen`. Generated values can feed maps, verdict decisions, interface selection, or other register-consuming expressions.

## Risks
The incremental counter is dynamically allocated and must be freed on destroy. Range overflow checks prevent wraparound after offset addition. The first incremental value is zero plus offset because the counter starts at `modulus - 1`.

## Test/build signals
Tests should cover incremental wraparound, random range limits, offset handling, zero modulus rejection, overflow rejection, dump round trips, and destroy after init failure.
