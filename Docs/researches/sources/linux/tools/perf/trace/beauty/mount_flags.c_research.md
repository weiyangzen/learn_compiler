# Research: sources/linux/tools/perf/trace/beauty/mount_flags.c

## Purpose
Formats `mount(2)` mount flag bitmasks for perf trace.

## Important APIs/Data Structures
Uses `syscall_arg__scnprintf_mount_flags`, `syscall_arg__mask_val_mount_flags`, and generated `mount_flags_array.c` with `MS_` prefix handling.

## Control Flow
Before formatting, the mask helper strips the historical `MS_MGC_VAL` magic from the high bits. Remaining flags are printed through the generated strarray flag decoder.

## Dependencies
Depends on `sys/mount.h`, Linux `MS_*` constants, `linux/log2.h`, and the generated mount flags table.

## Integration Points
Integrated into perf trace mount syscall argument decoding, including a separate mask hook for normalizing raw values.

## Risks
Old mount magic handling is intentional but could surprise readers comparing raw syscall values. New mount flags need generator updates to avoid numeric fallbacks.

## Test/Build Signals
Build signal is generated `mount_flags_array.c` compiling. Runtime signal is mount flags shown as `MS_*` names without stale magic bits.
