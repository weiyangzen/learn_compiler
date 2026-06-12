# Research: sources/linux/fs/cachefiles/Makefile

## Purpose
This Makefile defines how the CacheFiles module object is assembled. It collects the core cache, daemon, fscache interface, I/O, naming, security, volume, and xattr implementation files into `cachefiles.o`.

## Important APIs and Data Structures
The important build variables are `cachefiles-y`, conditional additions to `cachefiles-$(CONFIG_...)`, and `obj-$(CONFIG_CACHEFILES)`. There are no runtime data structures here, but the object grouping determines which C files share one module image.

## Control Flow
When `CONFIG_CACHEFILES` is enabled, Kbuild builds `cachefiles.o`. The base object list always includes `cache.o`, `daemon.o`, `interface.o`, `io.o`, `key.o`, `main.o`, `namei.o`, `security.o`, `volume.o`, and `xattr.o`. `error_inject.o` is appended only when `CONFIG_CACHEFILES_ERROR_INJECTION` is set. `ondemand.o` is appended only when `CONFIG_CACHEFILES_ONDEMAND` is set.

## Dependencies
The Makefile depends on symbols defined by `fs/cachefiles/Kconfig`. Runtime dependencies are expressed in Kconfig, not here. The core object set assumes the common declarations in `internal.h`.

## Integration Points
This file integrates CacheFiles into the kernel build. It maps feature symbols to implementation files and ensures `/dev/cachefiles`, FS-Cache operations, VFS backing-store operations, and xattr coherency logic are linked together in one module or built-in unit.

## Risks
Changing the object list can cause missing symbol errors or feature stubs being used unexpectedly. Since on-demand and error injection have conditional declarations in `internal.h`, the Makefile must stay aligned with those config guards.

## Test and Build Signals
Build signals are clean Kbuild output for all relevant config combinations. Link-time errors around `cachefiles_ondemand_*` or `cachefiles_register_error_injection()` would indicate Makefile/Kconfig mismatch. Runtime module load confirms that the linked unit includes `main.o` and the daemon fops.
