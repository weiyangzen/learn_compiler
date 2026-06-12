# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_pool.c

## Purpose
Provides a small reference-counted resource pool utility used by PSFP stream filters, stream gates, and flow meters.

## Important APIs/Data Structures
The APIs are `sparx5_pool_idx_to_id()`, `sparx5_pool_put()`, `sparx5_pool_get()`, and `sparx5_pool_get_with_idx()`. Each pool element is a `struct sparx5_pool_entry` with at least `ref_cnt` and `idx`; IDs are one-based while array indexes are zero-based.

## Control Flow
`sparx5_pool_get()` finds the first unused entry, returns its one-based ID, and increments its reference count. `sparx5_pool_get_with_idx()` prefers an existing entry whose stored user index matches and has a nonzero refcount; otherwise it remembers the first free entry, stores the requested index there, and increments refcount. `sparx5_pool_put()` decrements a referenced entry or rejects a zero-ref entry.

## Dependencies
Depends on `sparx5_main_regs.h` and `sparx5_main.h` for shared type definitions. It has no direct hardware register dependencies.

## Integration Points
`sparx5_psfp.c` wraps this helper for stream filter, gate, and meter allocation. `sparx5_tc_flower.c` relies on the reference behavior to share PSFP gates/meters by TC hardware index.

## Risks
No bounds check is performed in `sparx5_pool_put()` after converting ID to index, so callers must validate IDs. `sparx5_pool_get_with_idx()` returns a positive reference count, and callers use `ret > 1` to skip reprogramming shared resources; misuse would either leak state or overwrite shared resources.

## Test/Build Signals
Useful runtime checks are duplicate TC gate/meter indexes sharing a single hardware resource, deletion decrementing references, and `-ENOSPC` on full pools. Build coverage validates the shared `struct sparx5_pool_entry` definition.
