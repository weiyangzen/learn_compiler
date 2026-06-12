# Research: sources/linux/drivers/md/bcache/debug.h

## Purpose
`debug.h` provides the conditional interface for bcache debug verification and debugfs cache-set setup. It lets production builds compile out expensive verification while keeping call sites simple.

## Important APIs/Data Structures
- Forward declares `struct bio`, `struct cached_dev`, and `struct cache_set`.
- Under `CONFIG_BCACHE_DEBUG`, declares `bch_btree_verify()` and `bch_data_verify()`.
- Under non-debug builds, defines inline no-op versions of the verification functions.
- Defines debug option macros `expensive_debug_checks(c)`, `key_merging_disabled(c)`, and `bypass_torture_test(d)` to either read runtime flags or return zero.
- Under `CONFIG_DEBUG_FS`, declares `bch_debug_init_cache_set()`; otherwise provides a no-op inline.

## Control Flow
- Call sites invoke verification and debug-option macros without local preprocessor branches.
- Build-time configuration selects either real debug behavior in `debug.c` or no-op/constant-zero behavior.

## Dependencies
- Uses bcache-defined runtime fields such as `expensive_debug_checks`, `key_merging_disabled`, and `bypass_torture_test` when debug is enabled.
- The real implementations depend on `debug.c`; no-op variants avoid bringing in debugfs or verification code.

## Integration Points
- `btree.c` uses `bch_btree_verify()` and `expensive_debug_checks()`.
- `extents.c` uses `expensive_debug_checks()` and `key_merging_disabled()`.
- `request.c` uses `bch_data_verify()` and `bypass_torture_test()`.
- Cache-set setup code can call `bch_debug_init_cache_set()` regardless of debugfs availability.

## Risks
- Debug-only behavior can hide expensive validation bugs from non-debug builds.
- Macros access fields directly in debug builds, so field renames in core bcache structures require coordinated updates.
- No-op verification in non-debug builds means callers must not rely on side effects from verification functions.

## Test/Build Signals
- Matrix builds with and without `CONFIG_BCACHE_DEBUG`/`CONFIG_DEBUG_FS` validate both declaration sets.
- Runtime tests with debug enabled should exercise data verification, btree verification, key-merge disabling, and bypass torture behavior.
