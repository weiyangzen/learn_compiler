# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/exec_target.c

## Purpose
Provides a minimal executable target for exec-cost measurements without libc startup overhead.

## Important APIs/Data Structures
Defines `_start` directly and invokes the raw exit syscall via `<sys/syscall.h>`.

## Control Flow
When executed, `_start` immediately exits, giving the parent benchmark a tiny deterministic exec payload.

## Dependencies
Depends only on raw syscall numbers and the ABI entry convention used by the compiler/linker.

## Integration Points
Used by `fork.c` when measuring exec or vfork+exec loops; built as `TEST_GEN_FILES` rather than a test program.

## Risks
Because it bypasses libc, build/link flags must produce a valid entry symbol and avoid assumptions about standard startup.

## Test/Build Signals
Build success creates `exec_target`; runtime signal is indirect through the fork benchmark successfully execing it repeatedly.
