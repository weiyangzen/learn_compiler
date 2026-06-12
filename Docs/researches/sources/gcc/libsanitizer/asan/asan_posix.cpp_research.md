# Research: sources/gcc/libsanitizer/asan/asan_posix.cpp

## Purpose
Implements POSIX-specific runtime support shared across Unix-like platforms: deadly-signal reporting, stack unpoisoning, thread-specific data management, at-fork synchronization, and leak-check-at-exit registration.

## Important APIs/data structures
- `AsanOnDeadlySignal`, `PlatformUnpoisonStacks`.
- TSD API: `AsanTSDInit`, `AsanTSDGet`, `AsanTSDSet`, `PlatformTSDDtor`.
- Fork hooks: `BeforeFork`, `AfterFork`, `InstallAtForkHandler`.
- `InstallAtExitCheckLeaks`.
- NetBSD static-runtime fallback `struct tsd_key` and the pthread-key based implementation for other targets.

## Control flow
On a fatal signal, `AsanOnDeadlySignal` constructs a `SignalContext` and forwards it to the reporting layer. `PlatformUnpoisonStacks` unpoisons the alternate signal stack and, if currently running on it, also unpoisons the default stack using thread stack/TLS discovery. TSD setup either uses a thread-local fallback on static NetBSD or `pthread_key_create` elsewhere; the destructor path may reschedule itself for repeated pthread destructor iterations before finally invoking `AsanThread::TSDDtor`. `InstallAtForkHandler` registers pre/post-fork callbacks that lock LSan globals, thread registries, allocators, poison history, and the stack depot across fork. Leak-check-at-exit registration chooses fatal or recoverable leak-check callbacks depending on flags.

## Dependencies
- ASan interceptors, internal state, mapping, poisoning, reporting, stack helpers.
- LeakSanitizer for locks and leak checking.
- POSIX pthread, signal, resource, and stack/TLS helper APIs from sanitizer-common.

## Integration points
- Supplies platform implementations promised by `asan_internal.h`.
- Fork locking cooperates with poisoning history and LSan/stack-depot state to avoid deadlocks or corruption.
- Signal handling feeds directly into `asan_report.cpp`.

## Risks
- Fork handling is intentionally disabled on several platforms due to missing futex-wait support or known hangs.
- TSD destructor sequencing is platform-sensitive; mishandling can leave stale current-thread pointers visible to signal handlers.
- Stack-unpoison logic around alternate signal stacks must match kernel/libc behavior to avoid false positives in signal-heavy code.

## Test/build signals
- Platform-conditional code paths for NetBSD, FreeBSD, Linux, Solaris, Apple, and Haiku indicate broad build coverage requirements.
- Leak-check-at-exit behavior is controlled by runtime flags, making it easy to validate in end-to-end tests.
