# Research: sources/linux/lib/ts_bm.c

## Purpose
This file implements the Boyer-Moore textsearch algorithm module named `bm`, optimized for performance on block data where matches do not need to span block boundaries.

## Important APIs/Data Structures
`struct ts_bm` stores the pattern, pattern length, a 256-entry bad-character shift table, and a flexible good-suffix shift table. The module provides `bm_find()`, `bm_init()`, `bm_get_pattern()`, and `bm_get_pattern_len()` through `struct ts_ops bm_ops`.

## Control Flow
`bm_init()` rejects zero-length patterns and size overflows, allocates a textsearch config, stores an uppercase pattern when `TS_IGNORECASE` is set, and computes bad/good shift tables. `bm_find()` repeatedly asks the caller for blocks, scans from right to left within each block, returns the absolute match offset, or advances by Boyer-Moore shifts. Module init registers `bm_ops`; exit unregisters it.

## Dependencies
The file depends on the generic textsearch core, ctype helpers, overflow-check helpers, module infrastructure, and caller-provided `get_next_block()`.

## Integration Points
It integrates with `textsearch_prepare("bm", ...)` via `textsearch_register()`. Consumers retrieve the original configured pattern through the `get_pattern` callbacks.

## Risks
The file documents that BM can miss matches split across multiple data blocks because it matches right-to-left inside a block. Pattern sizing must avoid arithmetic overflow because pattern storage follows the flexible shift table in one allocation.

## Test/Build Signals
Build success verifies the `ts_ops` contract. Runtime signals include successful `bm` registration, `-EINVAL` for empty or overflowing pattern sizes, and correct match offsets for contiguous in-block matches.
