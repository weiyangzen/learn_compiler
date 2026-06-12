# Research: sources/llvm-project/libc/test/integration/src/unistd/fork_test.cpp

## Purpose
Integration test for `fork` and related wait/gettid/atfork behavior.

## Important APIs/data structures
Uses `fork`, `wait`, `wait4`, `waitpid`, `raise`, `exit`, `pthread_atfork`, `gettid`, `syscall_impl`, wait status macros, and static atfork state variables.

## Control flow
The test forks children that exit normally, children that raise `SIGUSR1`, a child around registered atfork callbacks, and a child used to compare libc `gettid` with the raw syscall result.

## Dependencies
Depends on libc process, wait, signal, pthread-atfork, OS syscall, and stdlib exit support.

## Integration points
Exercises process lifecycle semantics across multiple libc subsystems in a single integration binary.

## Risks
Child control flow returns into the same test binary; incorrect early returns, wait status decoding, or atfork callback ordering can create confusing failures.

## Test/build signals
Passing requires positive child pids, expected wait status classifications, callback state split between parent and child, and `gettid` equality with `SYS_gettid`.
