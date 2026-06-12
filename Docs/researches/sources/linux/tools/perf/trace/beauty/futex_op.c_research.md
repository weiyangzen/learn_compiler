# Research: sources/linux/tools/perf/trace/beauty/futex_op.c

## Purpose
This file formats the futex operation argument and masks syscall arguments that are not meaningful for the selected futex command.

## Important APIs/data structures
It provides fallback definitions for newer futex constants and defines `syscall_arg__scnprintf_futex_op()`, aliased as `SCA_FUTEX_OP`. The local `enum syscall_futex_args` assigns bit positions for futex syscall arguments such as `uaddr`, `op`, `val`, `timeout`, `uaddr2`, and `val3`.

## Control flow
The formatter splits `arg->val` into `cmd = op & FUTEX_CMD_MASK`, switches on the command, prints the command name or hex fallback, and updates `arg->mask` to hide arguments unused by that command. It then appends `PRIVATE_FLAG` and `CLOCK_REALTIME` suffixes when those bits are present.

## Dependencies
It depends on `<linux/futex.h>` plus surrounding perf trace beauty context for `struct syscall_arg`, `scnprintf()`, and `size_t`.

## Integration points
`SCA_FUTEX_OP` is used by syscall argument tables for futex operations. Its mask side effects directly influence which remaining futex syscall arguments perf trace displays.

## Risks
Futex semantics are dense and command-specific; incorrect masks can hide needed arguments or show irrelevant ones. New futex commands or flags require updates. Fallback definitions reduce build friction but can lag kernel behavior.

## Test/build signals
Build success confirms available futex constants or fallbacks. Runtime validation is readable futex operation output and command-appropriate argument suppression.
