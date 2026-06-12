# Research: sources/linux/tools/perf/trace/beauty/renameat.c

## Purpose
Formats `renameat2` flag bitmasks.

## Important APIs/Data Structures
Exposes `syscall_arg__scnprintf_renameat2_flags` and uses generated `rename_flags_array.c` with `RENAME_` prefix.

## Control Flow
The raw flags argument is decoded through `strarray__scnprintf_flags`, yielding known names and numeric residual bits.

## Dependencies
Depends on generated rename flag arrays from the local fs UAPI header.

## Integration Points
Integrated into perf trace for the `renameat2` flags argument.

## Risks
New rename flags require regenerating the array; otherwise output falls back numerically.

## Test/Build Signals
Build signal is generated array compilation. Runtime signal is `RENAME_NOREPLACE`, `RENAME_EXCHANGE`, or similar symbolic output.
