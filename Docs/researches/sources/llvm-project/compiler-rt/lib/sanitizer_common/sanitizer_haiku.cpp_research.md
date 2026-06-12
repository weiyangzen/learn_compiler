# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_haiku.cpp

## Purpose
`sanitizer_haiku.cpp` implements Haiku-specific low-level libc and syscall wrappers for sanitizer runtimes. It adapts the sanitizer internal API to Haiku kernel syscalls and libc symbols.

## Important APIs/Data Structures
`GetRealLibcAddress` resolves wrapped libc functions through `dlsym`. Helper macros `DEFINE__REAL` and `_REAL` cache and call real functions. Implemented APIs include `internal_mmap`, `internal_munmap`, `internal_mprotect`, file descriptor operations, read/write, stat/fstat/lstat, process/thread/time wrappers, signal set operations, `internal_sigprocmask`, `internal_clone`, and more.

## Control Flow
Most wrappers either call Haiku kernel entry points directly or lazily resolve the real libc symbol before forwarding. `internal_mmap` translates POSIX-like flags/protections into Haiku area mapping parameters and calls `_kern_map_file`. EINTR-sensitive read/write operations use `HANDLE_EINTR`.

## Dependencies
The file is guarded by `SANITIZER_HAIKU`. It includes sanitizer common headers plus Haiku/POSIX headers such as mmap, resource, stat, time, dlfcn, fcntl, pthread, sched, signal, and Haiku system syscall headers.

## Integration Points
This file satisfies declarations from `sanitizer_libc.h` and related platform hooks for Haiku builds. Other sanitizer common code can call `internal_open`, `internal_read`, `internal_getpid`, and similar APIs without knowing Haiku syscall details.

## Risks
Some functions are unimplemented or fatal, notably `internal_mremap` and `internal_prctl`. Symbol names such as `_stat_current` and `__clock_gettime50` are ABI-sensitive. The `internal_ftruncate` function has unreachable leftover code after returning through the real function.

## Test/Build Signals
Haiku builds validate syscall and symbol availability. Runtime tests should exercise mmap/protection, file I/O, stat wrappers, errno propagation, process IDs, signal mask handling, and failure paths for unsupported functions.
