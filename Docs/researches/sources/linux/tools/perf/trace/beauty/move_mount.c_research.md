# Research: sources/linux/tools/perf/trace/beauty/move_mount.c

## Purpose
Formats `move_mount(2)` flag bitmasks for perf trace.

## Important APIs/Data Structures
Provides `syscall_arg__scnprintf_move_mount_flags` over a generated `move_mount_flags` strarray with `MOVE_MOUNT_` prefix.

## Control Flow
The syscall argument value is passed unchanged to `strarray__scnprintf_flags`, which emits known flag names and preserves unknown bits numerically.

## Dependencies
Depends on `beauty.h`, `linux/log2.h`, and generated `move_mount_flags_array.c`.

## Integration Points
Used by perf trace for the `move_mount` flags argument.

## Risks
Coverage depends entirely on the generated table matching the local UAPI mount header.

## Test/Build Signals
Build signal is generated table compilation. Runtime signal is readable `MOVE_MOUNT_*` output.
