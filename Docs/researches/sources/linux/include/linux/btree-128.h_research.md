# Research: sources/linux/include/linux/btree-128.h

## Purpose
Provides typed wrapper functions for the generic B+tree implementation when keys are two `u64` values, giving callers a safer 128-bit-key interface.

## Important APIs/Data Structures
Defines `struct btree_head128` wrapping `struct btree_head`, references external `btree_geo128`, and exposes `btree_init128()`, `btree_lookup128()`, `btree_insert128()`, `btree_update128()`, `btree_remove128()`, `btree_last128()`, `btree_get_prev128()`, merge and visitor helpers, plus `btree_for_each_safe128`.

## Control Flow
Each inline wrapper builds a local `u64 key[2]`, casts it to `unsigned long *`, and delegates to the generic B+tree routine with `btree_geo128`. Iteration walks backward through `last` and `get_prev`.

## Dependencies
Depends on declarations from `linux/btree.h`, especially `struct btree_head`, `struct btree_geo`, and the generic operations.

## Integration Points
Used by kernel users needing ordered pointer maps keyed by 128-bit compound identifiers.

## Risks
The cast from `u64[2]` to `unsigned long *` relies on geometry and architecture assumptions. Values must be non-NULL for insertion, and duplicate keys are invalid.

## Test/Build Signals
Compile verifies generic B-tree symbols. Tests should cover insert, lookup, update, remove, reverse iteration, visitor callbacks, merge behavior, and 32-bit versus 64-bit builds.
