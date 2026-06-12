# Research: sources/llvm-project/libc/src/signal/linux/sigprocmask.cpp

## Purpose
Implements sigprocmask using the Linux rt_sigprocmask wrapper with POSIX errno behavior.

## Important APIs/Data Structures
Public API is int sigprocmask(int how, const sigset_t *set, sigset_t *oldset).

## Control Flow
Calls linux_syscalls::rt_sigprocmask. Success returns 0; failure sets libc_errno to the wrapper error and returns -1.

## Dependencies
Includes "src/signal/sigprocmask.h", "hdr/types/sigset_t.h", "src/__support/OSUtil/linux/syscall_wrappers/rt_sigprocmask.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h".

## Integration Points
Shares the same kernel mask primitive as pthread_sigmask but exposes libc errno-return semantics.

## Risks
The distinction from pthread_sigmask is easy to regress because both wrappers call the same syscall helper.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
