# Research: sources/linux/include/net/netns/nftables.h

## Purpose
Defines the small nftables state embedded directly in `struct net` for generation cursor and base sequence tracking.

## Important APIs/Data Structures
`struct netns_nftables` stores `base_seq` and `gencursor`.

## Control Flow
nftables transaction code flips `gencursor` to select current versus next generation and uses sequence state for transaction visibility.

## Dependencies
Depends on nftables core generation-mask helpers in `nf_tables.h`.

## Integration Points
Read by `nft_genmask_cur()`, `nft_genmask_next()`, and related transaction helpers.

## Risks
Generation cursor values are interpreted through inverted active bits; incorrect updates can make old and new rulesets visible at the same time or hide both.

## Test/Build Signals
Runtime signals include consistent nftables commits/aborts and packet paths seeing either old or new generation, never partial state.
