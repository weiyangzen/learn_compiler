# Research: sources/gcc/libsanitizer/lsan/lsan_common_linux.cpp

## Purpose
This file supplies Linux/NetBSD-specific platform hooks for the common leak checker. It discovers the dynamic linker for special suppression handling, scans ELF writable load segments as globals, and wraps stop-the-world in a `dl_iterate_phdr` callback to avoid libdl lock deadlocks.

## Important APIs/data structures
- `linker` is a cached `LoadedModule` copy used by `GetLinker()`.
- TLS `disable_counter` implements per-thread disable/enable state.
- `ProcessGlobalRegionsCallback` filters `PT_LOAD|PF_W` program headers and forwards them to `ScanGlobalRange`.
- `HandleLeaks()` enforces nonzero `exitcode` via `Die()` because Linux cannot intercept exit status as gracefully as Fuchsia or Darwin.

## Control flow
`InitializePlatformSpecificModules()` iterates loaded modules, identifies the dynamic linker by `AT_BASE` or library name, and records exactly one match. `LockStuffAndStopTheWorld()` passes the generic callback through `dl_iterate_phdr`, so the parent thread already holds the libdl lock before the tracer re-enters `dl_iterate_phdr` during stop-the-world.

## Dependencies
The file uses `<link.h>` plus sanitizer-common support for module enumeration, `getauxval`, ELF/loader utilities, common flags, and stack traces. It relies on generic scanning and reporting functions from `lsan_common.h`.

## Integration points
`lsan_common.cpp` calls `GetLinker()` to suppress linker-origin allocations such as dynamic TLS and calls `ProcessGlobalRegions()` while building the root set. The stop-the-world wrapper is also a platform prerequisite for the generic leak-check callback.

## Risks
If the linker cannot be found, or more than one module matches, dynamic-loader allocations may be reported as leaks. The lock workaround depends on libc’s current reentrancy behavior for `dl_iterate_phdr`; if that assumption changes, leak checking can hang. `HandleLeaks()` intentionally crashes in the atexit path, so behavior differs from platforms that can rewrite exit status.

## Test/build signals
The file is active only for `CAN_SANITIZE_LEAKS && (SANITIZER_LINUX || SANITIZER_NETBSD)`. The warning paths are visible through `VReport`, and its comments explicitly describe the libdl deadlock scenario that platform regression tests should protect.
