# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_solaris.cpp

## Purpose
This file supplies Solaris-specific low-level libc and timing wrappers for sanitizer runtimes. It is the portability layer that lets the common runtime avoid direct libc dependencies while still implementing mmap, file I/O, process control, and coarse futex-like waits on Solaris.

## Important APIs/Data Structures
Key exported wrappers include `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_open`, `internal_read`, `internal_write`, `internal_stat`/`lstat`/`fstat`, `internal_sched_yield`, `internal_execve`, `internal_waitpid`, `internal_getpid`, `internal_clock_gettime`, `NanoTime`, `FutexWait`, and `FutexWake`. The file also defines helper macros that bind `_REAL` and `_REAL64` Solaris libc entry points to sanitizer `internal_*` shims.

## Control Flow
Most functions are thin adapters that forward to underscored Solaris libc symbols or direct system APIs while normalizing signatures to sanitizer types. `FutexWait` is intentionally only a yield-based stub, and `usleep` is reimplemented with `nanosleep`.

## Dependencies
It depends on Solaris headers, `sanitizer_common.h`, `sanitizer_libc.h`, flags, platform-limit declarations, and procmaps support. The code also assumes Solaris naming conventions for real libc entry points such as `_open` or `_mmap64`.

## Integration Points
These wrappers are consumed by the rest of the sanitizer runtime whenever it needs OS services but cannot safely call libc directly. `sanitizer_procmaps_solaris.cpp` and other Solaris backends rely on this file's `internal_*` I/O and process helpers.

## Risks
Several comments explicitly mark declarations as potentially wrong or incomplete, especially `getdents`, signal-set APIs, and the lack of a true futex implementation. Because many wrappers are ABI-sensitive, Solaris or Illumos version mismatches can quietly break low-level runtime behavior.

## Test/Build Signals
This file only builds on `SANITIZER_SOLARIS`. Good runtime signals are successful file/proc access and absence of deadlocks despite the intentionally weak futex emulation.
