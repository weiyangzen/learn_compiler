# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_common_linux.cpp

## Purpose
Provides Linux and NetBSD implementations for common LSan platform hooks. It finds the dynamic linker, scans writable load segments as globals, supplies the thread-local disable counter, and wraps stop-the-world in a `dl_iterate_phdr` callback to avoid loader-lock deadlocks.

## Important APIs/Data Structures
Important APIs include `InitializePlatformSpecificModules`, `ProcessGlobalRegions`, `GetLinker`, `DisabledInThisThread`, `DisableInThisThread`, `EnableInThisThread`, `HandleLeaks`, and `LockStuffAndStopTheWorld`. `LoadedModule *linker` records the unique dynamic linker module when found.

## Control Flow
Initialization walks loaded modules and identifies the linker via `getauxval(AT_BASE)` or library-name matching. Global scanning iterates program headers and scans writable `PT_LOAD` ranges. Leak handling calls `Die()` when an exit code is configured. Stop-the-world is invoked from inside `dl_iterate_phdr` while LSan holds thread and allocator locks.

## Dependencies
Depends on `<link.h>`, sanitizer Linux helpers, `getauxval`, common flags, stack depot support, and `lsan_common.h`. The file is gated to leak-capable Linux or NetBSD builds.

## Integration Points
Integrates with `LeakSuppressionContext` through `GetLinker`, which lets common code suppress dynamic linker allocations such as dynamic TLS. It also provides the platform global root source used by `ClassifyAllChunks`.

## Risks
Risks include failing to identify the unique linker, which can report loader/TLS allocations as leaks, and deadlocks if stop-the-world is not entered through the loader-lock workaround. Program-header scanning is conservative and depends on writable load segments matching global storage.

## Test/Build Signals
Build signals include `SANITIZER_USE_GETAUXVAL` selection and `CAN_SANITIZE_LEAKS && (SANITIZER_LINUX || SANITIZER_NETBSD)`. Tests should cover linker detection, global scanning through `dl_iterate_phdr`, `LSAN_OPTIONS` disable-counter behavior, and leak exit-code handling.

