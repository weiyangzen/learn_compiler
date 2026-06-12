# Research: sources/linux/fs/cachefiles/error_inject.c

## Purpose
`error_inject.c` provides optional runtime fault injection for CacheFiles. It exposes a sysctl value that other CacheFiles code reads through inline helpers in `internal.h` to simulate read, write, allocation-space, and remove errors.

## Important APIs and Data Structures
The key global is `unsigned int cachefiles_error_injection_state`. The file registers a sysctl table named `cachefiles/error_injection` using `proc_douintvec`. Public functions are `cachefiles_register_error_injection()` and `cachefiles_unregister_error_injection()`.

## Control Flow
Module initialization calls `cachefiles_register_error_injection()`, which registers the sysctl table and returns `-ENOMEM` if registration fails. Module exit calls `cachefiles_unregister_error_injection()`. Actual error decisions are in `internal.h`: bit 1 injects `-EIO` for read/write/remove, and bit 0 injects `-ENOSPC` for writes unless the `-EIO` bit is set.

## Dependencies
This file is compiled only under `CONFIG_CACHEFILES_ERROR_INJECTION`, which depends on `CACHEFILES` and `SYSCTL`. It depends on Linux sysctl registration APIs and the shared `internal.h` declarations.

## Integration Points
Fault injection is consumed throughout `cache.c`, `interface.c`, `io.c`, `namei.c`, `volume.c`, and `xattr.c` through `cachefiles_inject_read_error()`, `cachefiles_inject_write_error()`, and `cachefiles_inject_remove_error()`. `main.c` owns registration and unregistration.

## Risks
Because the state is global to the module, injected failures affect all CacheFiles caches. Tests using it must reset the value to avoid contaminating later runs. The sysctl allows broad fault coverage but does not target individual objects or operations.

## Test and Build Signals
Build signal is successful compilation with `CONFIG_CACHEFILES_ERROR_INJECTION=y`. Runtime signals include `/proc/sys/cachefiles/error_injection` appearing, writes to the sysctl changing failure behavior, and CacheFiles error paths producing expected `-EIO` or `-ENOSPC` handling without leaks.
