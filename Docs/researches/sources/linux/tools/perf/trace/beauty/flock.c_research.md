# Research: sources/linux/tools/perf/trace/beauty/flock.c

## Purpose
This file formats `flock` operation flags for perf trace.

## Important APIs/data structures
It defines fallback mandatory-locking constants `LOCK_MAND`, `LOCK_READ`, `LOCK_WRITE`, and `LOCK_RW`. The exported formatter is `syscall_arg__scnprintf_flock()`.

## Control flow
The formatter reads `arg->val` as the operation bitmask. Zero prints `NONE`; otherwise each known lock command is appended with optional `LOCK_` prefix and `|` separators, consumed bits are cleared, and remaining unknown bits are appended in hex.

## Dependencies
The file depends on `beauty.h`, Linux kernel-style `scnprintf()`, and `<linux/fcntl.h>` lock constants.

## Integration points
`beauty.h` exposes this formatter as `SCA_FLOCK` for flock syscall argument tables.

## Risks
The macro cleanup uses `#undef P_OP` even though the local macro is named `P_CMD`; because the macro is local to this file section, this is harmless in ordinary compilation but easy to misread. New lock flags would print as hex until added.

## Test/build signals
Build success confirms lock constants and formatter declarations are compatible. Runtime validation is symbolic output such as `SH`, `EX|NB`, or prefixed `LOCK_EX|LOCK_NB`.
