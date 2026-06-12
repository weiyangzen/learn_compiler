# Research: sources/linux/kernel/module/stats.c

## Purpose
This file implements debugfs statistics for module loading, focusing on memory costs and duplicate-load failures. It helps diagnose wasted virtual memory during failed or racing module loads.

## Important APIs/Data Structures
Internal APIs are `mod_stat_bump_invalid()`, `mod_stat_bump_becoming()`, and `try_add_failed_module()`. Global counters include `total_mod_size`, `total_text_size`, `invalid_kread_bytes`, `invalid_decompress_bytes`, `invalid_becoming_bytes`, `invalid_mod_bytes`, `modcount`, `failed_kreads`, `failed_decompress`, `failed_becoming`, and `failed_load_modules`. Duplicate failures use `struct mod_fail_load` on `dup_failed_modules`.

## Control Flow
The main loader increments counters on successful load, file-read failure, decompression failure, pre-allocation failure, and post-allocation failure. Duplicate module names are tracked with a reason bitmask. `module_stats_init()` creates individual debugfs counters and a synthesized `stats` file. Reading `stats` snapshots counters, computes totals and averages, warns on inconsistent counter/byte pairs, and appends a bounded duplicate-failure table under `module_mutex`.

## Dependencies
The file depends on debugfs, atomics, RCU list traversal, module mutex protection, math helpers, and `internal.h` declarations. It is compiled only with `CONFIG_MODULE_STATS`, which selects `MODULE_DEBUGFS`.

## Integration Points
`main.c` calls the bump helpers and duplicate tracker around load failure paths and successful init. `Kconfig` documents its purpose under module debugging.

## Risks
The statistics are approximate by design and use atomic counters to avoid heavy synchronization. Duplicate failure records are never pruned here, so memory use grows with distinct failed duplicate names. The debugfs read path allocates a bounded buffer and truncates the failed module list after a fixed maximum.

## Test/Build Signals
Runtime signals appear under debugfs `modules/` as counters and `stats`. Values should increase when module reads, decompressions, duplicate loads, or post-allocation load failures are induced.
