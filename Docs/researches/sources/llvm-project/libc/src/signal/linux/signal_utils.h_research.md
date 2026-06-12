# Research: sources/llvm-project/libc/src/signal/linux/signal_utils.h

## Purpose
Provides Linux-only signal ABI helpers shared by sigaction, signal set manipulation, sigprocmask, pthread_sigmask, and fork/spawn signal coordination.

## Important APIs/Data Structures
Key structures and APIs are KernelSigaction, full_set, empty_set, add_signal, delete_signal, block_all_signals, restore_signals, unblock_signal, SigAbortGuard, unchecked_sigaction, and checked_sigaction.

## Control Flow
KernelSigaction converts between libc struct sigaction and the rt_sigaction kernel layout. Set helpers edit sigset_t bit words. SigAbortGuard takes a RawRwLock, blocks all signals, then restores the old mask on destruction. checked_sigaction validates signal numbers and serializes SIGABRT changes before calling unchecked_sigaction, which installs SA_RESTORER and invokes SYS_rt_sigaction.

## Dependencies
Includes "hdr/signal_macros.h", "hdr/types/siginfo_t.h", "hdr/types/sigset_t.h", "hdr/types/size_t.h", "hdr/types/struct_sigaction.h", "src/__support/OSUtil/linux/syscall_wrappers/rt_sigprocmask.h", "src/__support/OSUtil/linux/vdso.h", "src/__support/OSUtil/syscall.h", "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h", "src/__support/threads/raw_rwlock.h", <sys/syscall.h> and relies on rt_sigprocmask wrappers, vDSO rt_sigreturn lookup, syscall_impl, ErrorOr, signal macros, and RawRwLock.

## Integration Points
sigaction.cpp uses checked_sigaction; posix_spawn.cpp uses SigAbortGuard around fork; set entrypoints use full_set, empty_set, add_signal, and delete_signal.

## Risks
Kernel/libc sigaction layout mismatches, wrong sigset_t sizing, or missing SA_RESTORER would break signal delivery. The SIGABRT lock is concurrency-sensitive because it coordinates signal handler updates with fork/spawn.

## Test/Build Signals
Header-only inline helpers are covered by dependents' builds. The CMake signal_utils target lists the ABI, syscall, vDSO, ErrorOr, and RawRwLock dependencies needed to compile these inline paths.
