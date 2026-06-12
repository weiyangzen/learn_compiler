# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_netbsd.cpp

## Purpose
This file provides the NetBSD-specific implementation of the sanitizer OS abstraction layer. Unlike the mostly raw-syscall Linux path, it uses a mixture of weak libc entry points and `dlsym`-resolved real functions to avoid interception problems while still fitting NetBSD's libc and kernel interfaces.

## Important APIs/data structures
- `GetRealLibcAddress` and `DEFINE__REAL` macro: lazy resolver for libc functions via `dlsym(RTLD_NEXT)` or `RTLD_DEFAULT`.
- `internal_*` wrappers for memory mapping, file I/O, process control, signals, ptrace, time, sysctl, and clone.
- Weak imported syscall-ish symbols such as `__mmap`, `_sys_open`, `_sys_read`, `_sys___sigprocmask14`, `_sys___wait450`.
- NetBSD implementations of:
  - `GetTid`
  - `TgKill`
  - `NanoTime`
  - `internal_clock_gettime`
  - `internal_getdents`
  - `internal_sigfillset`, `internal_sigemptyset`, `internal_sigdelset`

## Control flow
- The file starts by resolving real libc symbols on demand. This avoids directly calling intercepted wrappers during sanitizer startup or internal operations.
- Some operations use weak low-level symbols directly when available (`__mmap`, `_sys_read`, `_sys_execve`, `_sys___wait450`), while others resolve ordinary libc functions via `DEFINE__REAL`.
- Unimplemented or unsupported operations fail loudly:
  - `internal_mremap` hard-asserts false,
  - `internal_prctl` prints an error and terminates.
- Sleep and timing paths translate sanitizer APIs into NetBSD's older-versioned libc entry points such as `__gettimeofday50`, `__clock_gettime50`, and `_sys___nanosleep50`.
- `internal_clone` uses the NetBSD `clone` symbol directly with the simpler signature declared in `sanitizer_linux.h` for NetBSD builds.

## Dependencies
- Internal sanitizer headers from common, flags, auxv, libc, linux declarations, mutex, placement-new, and procmaps layers.
- NetBSD system headers for sysctl, LWP/thread APIs, ptrace, exec, and ucontext.
- Dynamic symbol lookup via `dlsym`.

## Integration points
- Satisfies the declarations shared through `sanitizer_linux.h` for NetBSD targets.
- The generic code in `sanitizer_linux.cpp` and `sanitizer_linux_libcdep.cpp` contains NetBSD branches that assume these wrappers exist and have NetBSD-compatible semantics.
- Mutex/semaphore code relies on `internal_sched_yield`; signal handling uses the sigset and waitpid wrappers defined here.

## Risks
- The mix of weak low-level entry points and `dlsym` fallback means runtime behavior depends on libc symbol availability.
- `internal_mremap` and `internal_prctl` are intentionally missing, so higher-level code must avoid those paths on NetBSD.
- Using versioned libc symbols like `__stat50` and `__clock_gettime50` is correct for NetBSD today but tightly couples the file to that ABI surface.

## Test/build signals
- The file only builds for `SANITIZER_NETBSD`.
- Many wrappers use `CHECK` around weak symbols and resolved function pointers, so missing ABI pieces fail immediately.
- Successful runtime startup, file/process operations, and signal handling on NetBSD are the primary validation signals because the file itself contains no unit-test scaffolding.
