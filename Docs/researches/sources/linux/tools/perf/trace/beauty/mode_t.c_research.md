# Research: sources/linux/tools/perf/trace/beauty/mode_t.c

## Purpose
Formats `mode_t` bitmasks and file-type bits for syscall arguments such as file creation modes.

## Important APIs/Data Structures
Exposes `SCA_MODE_T` via `syscall_arg__scnprintf_mode_t` and uses `S_*` constants from `<sys/stat.h>` with fallback definitions for aggregate Linux macros.

## Control Flow
The formatter consumes known aggregate masks first, then file-type and permission bits, clearing each matched bit and appending any unknown residue as hex.

## Dependencies
Depends on system stat constants and compatibility definitions copied from Linux semantics.

## Integration Points
Used by perf trace syscall tables for mode arguments in open/create/chmod-like syscalls.

## Risks
Ordering aggregate masks before individual bits can produce compact names such as `S_IALLUGO`; this is readable but may obscure individual permissions. Host header differences can affect available constants.

## Test/Build Signals
Build signal is availability of stat macros. Runtime signal is symbolic file mode output with unknown bits preserved.
