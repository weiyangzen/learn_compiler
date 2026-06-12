# Research: sources/linux/tools/testing/selftests/signal/sas.c

## Purpose
This test validates `sigaltstack(SS_ONSTACK | SS_AUTODISARM)` behavior and verifies that `swapcontext()` from a signal handler does not cause the alternate signal stack to be reused and corrupt saved handler data.

## Important APIs/data structures
- Uses `sigaltstack`, `sigaction`, `getcontext`, `makecontext`, `swapcontext`, and `setcontext`.
- Includes `current_stack_pointer.h` to inspect `sp`.
- Uses `struct stk_data` on the signal stack to detect reuse/corruption.
- Uses `AT_MINSIGSTKSZ`, `SIGSTKSZ`, `SS_AUTODISARM`, and mmaped stacks.

## Control flow
`main` allocates an alternate signal stack and a user context stack, installs SIGUSR1 and SIGUSR2 handlers, enables `SS_AUTODISARM`, and raises SIGUSR1. The SIGUSR1 handler verifies it is on the altstack, writes sentinel data on that stack, checks that sigaltstack is disabled during handler execution, and swaps to a user context. The user context raises SIGUSR2, whose handler searches for and would corrupt reused altstack data. Control returns and the test verifies the sentinel survived and the final stack flags are `SS_AUTODISARM`.

## Dependencies
The test depends on Linux `SS_AUTODISARM` support, auxv `AT_MINSIGSTKSZ`, ucontext APIs, mmap `MAP_STACK`, and architecture-specific stack-pointer access.

## Integration points
It is built by the signal Makefile as `sas` and reports through `kselftest.h`.

## Risks
Some kernels do not support `SS_AUTODISARM`, in which case the test skips. ucontext APIs are not uniformly available across libcs, and stack-size assumptions rely on auxv reporting.

## Test/build signals
Build signal is the `sas` binary. Runtime signals are three planned checks: initial disabled altstack, disabled altstack inside the handler, and `SS_AUTODISARM` preserved after signal handling.
