# Research: sources/linux/tools/perf/trace/beauty/statx.c

## Purpose
Formats `statx(2)` mask arguments.

## Important APIs/Data Structures
Uses `syscall_arg__scnprintf_statx_mask` and generated `statx_mask_array.c` with `STATX_` prefix.

## Control Flow
The formatter decodes the mask as a bitmask via strarray helpers, preserving unknown bits numerically.

## Dependencies
Depends on generated tables from the local Linux `stat.h` UAPI copy and `linux/log2.h`.

## Integration Points
Integrated into perf trace decoding for `statx` requested-field masks.

## Risks
Generated exclusions for aggregate/deprecated masks mean some macro names are intentionally not emitted. New bits require regeneration.

## Test/Build Signals
Build signal is generated array compilation. Runtime signal is `STATX_TYPE|STATX_SIZE` style output.
