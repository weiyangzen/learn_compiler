# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common.cpp

## Purpose
Provides shared runtime state and utility implementations used across sanitizer tools. In this subset, it supplies fatal mmap/munmap reporting, path/module-name normalization, ANSI escape stripping, loaded-module mutation helpers, mmap accounting, process-name caching, malloc/free hook dispatch, sleep helpers, and weak default sanitizer interface hooks.

## Important APIs/Data Structures
- Global state:
  `SanitizerToolName`
  `current_verbosity`
  `PageSizeCached`
  `NumberOfCPUsCached`
  `stoptheworld_tracer_pid`
  `stoptheworld_tracer_ppid`
- Fatal reporters:
  `ReportMmapFailureAndDie`
  `ReportMunmapFailureAndDie`
- String/path helpers:
  `StripPathPrefix`
  `StripModuleName`
  `RemoveANSIEscapeSequencesFromString`
  `TemplateMatch`
- `LoadedModule` method implementations:
  `set`
  `setUuid`
  `clear`
  `addAddressRange`
  `containsAddress`
- Mmap accounting:
  static `g_total_mmaped`
  `IncreaseTotalMmap`
  `DecreaseTotalMmap`
- Process-name caching:
  `GetProcessName`
  `UpdateProcessName`
  `CacheBinaryName`
  `ReadBinaryNameCached`
  `ReadBinaryDir`
- Hook machinery:
  `RunMallocHooks`
  `RunFreeHooks`
  `InstallMallocFreeHooks`
  weak interface definitions for `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, `__sanitizer_ignore_free_hook`, `__sanitizer_report_error_summary`, and crash-state acquisition.

## Control Flow
The fatal mmap/munmap paths guard against recursive reporting with a static `recursion_count`; on recursion or raw mode they print a minimal message and die immediately, otherwise they emit a detailed report, optionally dump the process map, and terminate via `UNREACHABLE`. `StripPathPrefix` and `StripModuleName` normalize user-facing paths. `RemoveANSIEscapeSequencesFromString` walks the string in place with separate read/write pointers. `LoadedModule::clear` frees the owned module name and every address-range node, while `addAddressRange` allocates a new intrusive-list node through `InternalAlloc`. `IncreaseTotalMmap` and `DecreaseTotalMmap` update a global atomic counter and enforce `mmap_limit_mb` with `RAW_CHECK`. Hook dispatch first calls the exported weak hook, then iterates up to five installed custom hooks. The `__sanitizer_acquire_crash_state` interface uses `atomic_exchange` as a one-shot latch.

## Dependencies
- Includes allocator interface/internal headers, atomics, flags, internal interfaces, libc wrappers, and placement new.
- Uses `common_flags()` for summary and mmap-limit behavior.
- Uses `DumpProcessMap`, `ReadBinaryName`, `ReadLongProcessName`, `InternalAlloc`, `InternalFree`, `IntrusiveList`, and reporting functions from the broader sanitizer runtime.

## Integration Points
This file is a core implementation unit behind declarations in `sanitizer_common.h`. Many unrelated subsystems depend on it: allocators use mmap failure reporting and hooks, symbolization/module enumeration relies on `LoadedModule`, and external embedding points rely on the weak `__sanitizer_*` interface functions.

## Risks
- The file mixes global mutable state, weak hooks, and process-wide caches, so ordering during runtime initialization matters.
- `TemplateMatch` temporarily mutates the pattern buffer when it finds `*` or `$`; callers must not pass immutable storage if that assumption ever changes upstream.
- Hook installation is fixed at five entries and stops at the first null slot, so sparse arrays or over-registration are not tolerated.
- Fatal-report recursion guards are per-function static integers, not thread-specific; they prioritize fail-stop behavior over precision during cascaded failures.

## Test/Build Signals
Relevant signals include hook registration/dispatch tests, path normalization tests, ANSI stripping tests, mmap-limit enforcement, and crash-state acquisition behavior. Successful builds across multiple sanitizer tools are especially important because this file sits on many shared link paths.
