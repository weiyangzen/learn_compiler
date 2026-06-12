# Research: sources/linux/net/netfilter/nft_lookup.c

## Purpose
`nft_lookup.c` implements the `lookup` expression, testing packet-derived keys against nft sets and optionally retrieving mapped data into a destination register.

## Important APIs/data structures
The main private structure is `struct nft_lookup`, storing the set, source register, optional destination register, inversion flag, and set binding. Important functions are `nft_set_do_lookup()`, `nft_lookup_eval()`, `nft_lookup_init()`, `nft_lookup_validate()`, and lifecycle callbacks for set activation/deactivation.

## Control flow
Init looks up the named set, validates the source register length against set key length, parses inversion, optionally validates map output into a destination register, and binds the set. Evaluation calls `nft_set_do_lookup()`, which retries a miss if the nf_tables base sequence changed across a concurrent commit. If lookup fails, it checks a catchall element; if still absent it sets `NFT_BREAK`. On a match, it copies map data when requested and evaluates any set element update expressions.

## Dependencies
The file depends on nf_tables set backends, catchall lookup, set binding lifecycle, register parse/copy helpers, and generation sequence synchronization.

## Integration points
It registers expression name `lookup`. It directly optimizes set lookup dispatch under retpoline mitigation for known set backend ops and exports `nft_set_do_lookup()` for other expressions such as object maps.

## Risks
Map lookup with inversion is rejected because there is no meaningful data on inverted misses. Anonymous maps cannot be used as lookup-only maps. Concurrent commit retry logic is important to avoid false misses after element generation changes. Verdict maps require validation walking all set elements and catchall entries.

## Test/build signals
Tests should cover normal set membership, inverted lookup, named maps with destination registers, lookup-only named maps, anonymous map rejection, catchall elements, concurrent update stress, verdict map validation, and set lifecycle during rule replacement.
