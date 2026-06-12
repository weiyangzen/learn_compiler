# Research: sources/linux/tools/testing/selftests/signal/mangle_uc_sigmask.c

## Purpose
This test validates signal mask state across delivery, handler execution, queued standard signals, and explicit modification of `ucontext_t.uc_sigmask` inside a handler.

## Important APIs/data structures
- Uses `sigaction` with `SA_SIGINFO`, `sigset_t`, `ucontext_t`, and kselftest result helpers.
- Handlers are `handler_usr`, `handler_segv`, and `handler_verify_ucontext`.
- Global `cnt` tracks recursive SIGUSR1 delivery.

## Control flow
`main` installs a SIGUSR1 handler whose `sa_mask` blocks SIGSEGV, installs a SIGSEGV handler, and raises SIGUSR1. Inside the SIGUSR1 handler, the test raises SIGSEGV and SIGUSR1, verifies they are blocked during handler execution, checks the interrupted `uc_sigmask`, then adds SIGUSR2 to `uc_sigmask`. After returning, main verifies only one queued SIGUSR1 instance ran, SIGUSR2 remains blocked, and a later handler observes SIGUSR2 in the ucontext.

## Dependencies
The test depends on POSIX signal delivery semantics, Linux behavior copying modified ucontext signal masks back to the task mask, and standard-signal non-queueing semantics.

## Integration points
It is built by the signal Makefile and runs as a generic signal kselftest using `kselftest.h`.

## Risks
Signal behavior is subtle: the test intentionally relies on handler masks, default blocking of the delivered signal, and non-queued standard signals. Future changes to ucontext restoration semantics would directly affect expectations.

## Test/build signals
Build signal is the `mangle_uc_sigmask` binary. Runtime signal is a seven-test kselftest plan covering blocked ucontext entries, SIGSEGV delivery, SIGUSR1 recursion count, and persistent SIGUSR2 masking.
