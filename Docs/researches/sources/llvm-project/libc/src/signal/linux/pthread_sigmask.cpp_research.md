# Research: sources/llvm-project/libc/src/signal/linux/pthread_sigmask.cpp

## Purpose
Implements pthread_sigmask using the shared Linux rt_sigprocmask wrapper without touching libc_errno, matching pthread-style error returns.

## Important APIs/Data Structures
Public API is int pthread_sigmask(int how, const sigset_t *set, sigset_t *oldset).

## Control Flow
Calls linux_syscalls::rt_sigprocmask. On value, returns 0; on ErrorOr error, returns the error number directly.

## Dependencies
Includes "src/signal/pthread_sigmask.h", "hdr/types/sigset_t.h", "src/__support/OSUtil/linux/syscall_wrappers/rt_sigprocmask.h", "src/__support/common.h", "src/__support/macros/config.h".

## Integration Points
Shares the same kernel mask primitive as sigprocmask but exposes pthread error-return semantics.

## Risks
Mixing this with sigprocmask semantics would be a bug: pthread_sigmask must return errno values directly rather than setting libc_errno.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
