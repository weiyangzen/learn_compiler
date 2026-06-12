# Research: sources/linux/lib/ts_kmp.c

## Purpose
This file implements the Knuth-Morris-Pratt textsearch algorithm module named `kmp`, providing linear-time matching that can preserve state across data blocks.

## Important APIs/Data Structures
`struct ts_kmp` stores the configured pattern, pattern length, and flexible prefix table. The module provides `kmp_find()`, `kmp_init()`, `kmp_get_pattern()`, and `kmp_get_pattern_len()` through `struct ts_ops kmp_ops`.

## Control Flow
`kmp_init()` rejects zero-length patterns and size overflows, allocates one textsearch config containing the prefix table and pattern, computes prefix values, and stores uppercase pattern bytes for ignorecase searches. `kmp_find()` pulls blocks from `get_next_block()`, updates the KMP state `q` while scanning bytes, returns the absolute start offset when the full pattern matches, and stores the next search offset in `state->offset`. Module init registers `kmp_ops`; exit unregisters it.

## Dependencies
The file depends on the generic textsearch core, ctype helpers for `TS_IGNORECASE`, overflow-check helpers, and module infrastructure.

## Integration Points
It integrates with `textsearch_prepare("kmp", ...)` and supports textsearch callers that provide non-linear block data. It is the safer algorithm choice when matches may span fragments.

## Risks
The prefix table and pattern are packed in one allocation, so length overflow checks are required. Case-insensitive matching depends on uppercase conversion of both pattern and text. `state->offset` semantics are important for subsequent `textsearch_next()` style searches.

## Test/Build Signals
Build success verifies the `ts_ops` callbacks. Runtime signals include successful `kmp` registration, `-EINVAL` for empty or overflowing pattern sizes, and correct matching across block boundaries.
