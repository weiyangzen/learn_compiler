# Research: sources/linux/drivers/md/persistent-data/dm-space-map-metadata.c

## Purpose
This file implements the metadata-space allocator used by the transaction manager itself. It handles recursive allocation by queueing block operations while metadata updates allocate more metadata.

## Important APIs/data structures
`struct threshold` implements edge-triggered free-space callbacks. `bop_ring_buffer` stores deferred inc/dec operations. `struct sm_metadata` embeds `dm_space_map`, current and old `ll_disk`, allocation cursor, recursion count, transaction allocation count, deferred ops, and threshold state. It also defines bootstrap `dm_space_map` ops.

## Control flow
Normal inc/dec/new-block operations enter recursion tracking; nested operations enqueue bops instead of mutating immediately. On unwinding the outermost call, deferred bops are applied. Creation uses bootstrap allocation until the space map can account for its own blocks. Extend temporarily switches to bootstrap mode for the new region, then repeatedly applies bops and commits until stable.

## Dependencies
It depends on `dm-space-map.h`, `dm-space-map-common.h`, and `dm-space-map-metadata.h`.

## Integration points
`dm-transaction-manager.c` creates or opens this space map to manage metadata block refcounts. Threshold callbacks notify users as free metadata space drops.

## Risks
Recursive allocation limits are fixed by `MAX_RECURSIVE_ALLOCATIONS`. Mismanaging bootstrap/normal op-table switching can corrupt allocation accounting. Thresholds are edge-triggered and depend on accurate free counts.

## Test/build signals
Tests should cover create/open, recursive allocations, bops overflow, metadata max block cap, extend stabilization, threshold triggering, commit old/current copy, and root copy length checks.
