# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common.h

## Purpose
Acts as the main shared utility header for sanitizer runtimes. It declares process, memory, I/O, synchronization, reporting, math, module-enumeration, and low-level container helpers that multiple sanitizers build on top of.

## Important APIs/Data Structures
- Global constants and globals:
  `kWordSize`, `kCacheLineSize`, `kMaxPathLength`, `kErrorMessageBufferSize`, `SanitizerToolName`, `current_verbosity`, `PageSizeCached`.
- Memory and OS interfaces:
  mmap wrappers, protection helpers, shadow-memory reservation/mapping, process information, environment access, stack/address-space tuning.
- `ReservedAddressRange`: manages a reserved virtual-address interval with mapping/unmapping helpers.
- `LowLevelAllocator` and `GetGlobalLowLevelAllocator()`: low-level internal allocator primitives.
- Reporting and output:
  `Printf`, `Report`, `VPrintf`, `VReport`, `ReportErrorSummary`, `ScopedErrorReportLock`.
- Utility algorithms:
  `Sort`, `SortAndDedup`, `InternalLowerBound`, `MostSignificantSetBitIndex`, `LeastSignificantSetBitIndex`, `RoundUpTo`, `IsAligned`, `Min`, `Max`, `Swap`, and many character/string helpers elsewhere in the header.
- Module metadata:
  `LoadedModule`, nested `LoadedModule::AddressRange`, and `ListOfModules`.
- Shared stats struct:
  `StackDepotStats`.

## Control Flow
Most of the file is declarative, but it also contains many inline helpers that define core sanitizer behavior. Examples include lazy page-size caching in `GetPageSizeCached`, verbosity reads/writes via relaxed atomics, heap-sort in `Sort`, binary search in `InternalLowerBound`, range/alignment arithmetic, and the constructor/destructor lock discipline of `ScopedErrorReportLock`. `LoadedModule` and `ListOfModules` declarations define the lifecycle expected from the `.cpp` implementation: owned module names, intrusive address ranges, and vector-backed module lists with lazy initialization.

## Dependencies
- Pulls in `sanitizer_flags.h`, `sanitizer_internal_defs.h`, `sanitizer_libc.h`, `sanitizer_list.h`, and `sanitizer_mutex.h`.
- Many declarations expect platform-specific implementations elsewhere in libsanitizer, so this header is a nexus rather than a self-contained module.

## Integration Points
Nearly every sanitizer runtime source file depends on this header directly or indirectly. It is the shared contract between platform layers, allocators, signal handling, symbolization, reporting, and internal data structures. The `LoadedModule` and `ListOfModules` APIs tie module enumeration to symbolization and reporting, while math/sort helpers intentionally avoid depending on the C++ standard library.

## Risks
- This header is very broad; small changes can create wide rebuild and regression surfaces across all sanitizers.
- The inline algorithms and helpers are performance-sensitive and often intentionally non-stdlib, so seemingly cosmetic refactors can affect portability or binary size.
- Many APIs rely on implicit initialization or external locking conventions; misuse can compile cleanly but fail at runtime.
- Because this is a shared contract across multiple tool runtimes and platforms, compatibility drift between declaration and out-of-line implementation is a constant maintenance risk.

## Test/Build Signals
The strongest signal is broad sanitizer runtime build coverage across platforms. Targeted tests should cover inline helpers such as sorting, module-range containment, alignment/bit operations, and reporting-lock behavior, but in practice this header is validated mostly through the large surface area of downstream users.
