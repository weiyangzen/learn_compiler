# Research: sources/linux/tools/perf/trace/beauty/clone.c

## Purpose
This file formats `clone` syscall flag arguments and masks irrelevant follow-up arguments based on which clone flags are present.

## Important APIs/data structures
`clone__scnprintf_flags()` includes the generated `clone_flags_array.c` and defines a `CLONE_` string array. `syscall_arg__scnprintf_clone_flags()` defines bit masks for clone syscall argument positions and updates `arg->mask` for parent TID pointer, child TID pointer, and TLS arguments.

## Control flow
The formatter reads `arg->val` as clone flags. If `CLONE_PARENT_SETTID` is absent, it masks the parent TID pointer argument. If neither `CLONE_CHILD_SETTID` nor `CLONE_CHILD_CLEARTID` is present, it masks the child TID pointer argument. If `CLONE_SETTLS` is absent, it masks the TLS argument. It then formats the flags with `strarray__scnprintf_flags()`.

## Dependencies
The file depends on `beauty.h`, Linux kernel helpers, `<sched.h>` for `CLONE_*` constants, `<linux/log2.h>` for generated bit indexing, and the generated clone flags array.

## Integration points
`beauty.h` exposes this as `SCA_CLONE_FLAGS` for syscall argument format tables. The mask updates integrate with the higher-level perf trace argument printer to avoid displaying unused pointer arguments.

## Risks
Clone-like syscalls evolve and may use different argument layouts; this formatter's masks are tailored to the classic clone argument positions. Stale generated flag tables will print unknown bits numerically.

## Test/build signals
Build success requires generated clone flags. Runtime validation is readable `CLONE_*` flag output and absence of irrelevant clone pointer arguments when corresponding flags are not set.
