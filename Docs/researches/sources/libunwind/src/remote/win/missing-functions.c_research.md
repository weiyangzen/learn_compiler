# Research: sources/libunwind/src/remote/win/missing-functions.c

## Purpose
Provides intentionally incomplete POSIX-like shims so remote-only libunwind code can cross-compile on Windows hosts. The source comments explicitly scope it to single-threaded, read-only dump-debugging style usage.

## Important APIs/Data Structures
Important APIs include `getpagesize`, `sysconf`, `mmap`, `munmap`, several `pthread_*` routines, `sigfillset`, `read`, `write`, `close`, `stat`, `fstat`, and `unw_get_accessors_int`. There are no complex data structures; the file is a host-compatibility shim.

## Control Flow
Most functions are minimal stubs: anonymous `mmap` becomes `calloc`, mutex/TLS routines are no-ops, `pthread_once` emulates one-time init without thread safety, and file-I/O routines fail because the intended workflow should not need them. `unw_get_accessors_int` simply aliases `unw_get_accessors`.

## Dependencies
Depends on portability headers plus `libunwind_i.h` and `compiler.h`.

## Integration Points
Allows remote-only libunwind builds to link on Windows hosts without a real POSIX runtime.

## Risks
Risks are explicit: it is thread-unsafe, semantically incomplete, and unsuitable for workloads that expect real locking, file I/O, or memory-mapping behavior.

## Test/Build Signals
Build signal is successful linking of remote-only binaries on Windows. Runtime signal is limited to constrained dump-debugging scenarios not tripping over missing host services.
