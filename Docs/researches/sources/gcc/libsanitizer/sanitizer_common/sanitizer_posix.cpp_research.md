# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.cpp

## Purpose
This file implements the core POSIX backend utilities shared by sanitizer runtimes, focusing on memory mapping, file I/O, path handling, lightweight signal-context helpers, `/proc`-style mapping decoration, and generic process-map inspection.

## Important APIs/Data Structures
- Memory mapping API:
  - `GetMmapGranularity()`
  - `MmapOrDie()`, `MmapOrDieOnFatalError()`
  - `MmapAlignedOrDieOnFatalError()`
  - `MmapNoReserveOrDie()`
  - `MmapFixedOrDie()`, `MmapFixedOrDieOnFatalError()`
  - `MprotectNoAccess()`, `MprotectReadOnly()`, `MprotectReadWrite()`
  - `MmapNamed()`
- File helpers:
  - `OpenFile()`, `CloseFile()`, `ReadFromFile()`, `WriteToFile()`
  - `MapFileToMemory()`, `MapWritableFileToMemory()`
- Process-map and path helpers:
  - `MemoryRangeIsAvailable()`, `DumpProcessMap()`
  - `GetPwd()`, `IsPathSeparator()`, `IsAbsolutePath()`
  - `GetCodeRangeForFile()`
- Descriptor and mapping support:
  - `ReserveStandardFds()`
  - `ShouldMockFailureToOpen()`
  - `OpenReadsVaArgs()`
  - `GetNamedMappingFd()` and `DecorateMapping()` platform hooks.
- `SignalContext` methods `GetAddress()`, `IsMemoryAccess()`, `GetType()`, and `Describe()` provide a minimal portable view over `siginfo_t`.

## Control Flow
1. Mapping routines normalize sizes and addresses to page boundaries, call low-level `internal_mmap` wrappers, and update total mapped-memory accounting.
2. `MmapAlignedOrDieOnFatalError()` overallocates, trims leading and trailing fragments with `UnmapOrDie()`, and returns the aligned interior region.
3. File helpers convert high-level access modes to `open` flags, route through `internal_*` wrappers, and preserve sanitizer invariants such as reserved standard descriptors.
4. Process-map helpers walk `MemoryMappingLayout` to check availability, dump mappings, or find executable code ranges by module name.
5. Mapping-name decoration is platform-dependent: Linux may create a backing file in `/dev/shm`, Android may name anonymous VMAs via `prctl`, and other platforms fall back to anonymous mappings.

## Dependencies
- Includes `sanitizer_common.h`, `sanitizer_file.h`, `sanitizer_flags.h`, `sanitizer_libc.h`, `sanitizer_posix.h`, and `sanitizer_procmaps.h`.
- Uses low-level wrappers declared in [sanitizer_posix.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.h).
- Depends on `errno`, `fcntl`, `signal`, `sys/mman.h`, and platform-specific `MAP_*` behavior.

## Integration Points
- This is the common implementation behind memory allocation and file access used by AddressSanitizer, ThreadSanitizer, and related runtimes on POSIX targets.
- `MmapNamed()` is the integration point between generic mapping code and platform-specific mapping decoration hooks.
- `SignalContext` methods support higher-level signal reporting and fatal-error paths implemented elsewhere.
- Process-map scanning links this file to the `sanitizer_procmaps` subsystem.

## Risks
- `MemoryRangeIsAvailable()` is explicitly noted as thread-unsafe because process mappings can change while scanning cached maps.
- Fixed-address mapping helpers assume control over address space regions; misuse can collide with existing mappings.
- Linux `/dev/shm` naming and Android `prctl` decoration are optional and flag-driven, so map naming behavior varies significantly by platform.
- The test-only open-failure injection for `/proc/` paths can change behavior in subtle ways if flags are set unexpectedly.

## Test/Build Signals
- The file has straightforward runtime behavior and is likely exercised heavily by any sanitizer startup, shadow mapping, or report-file logic on POSIX.
- Error paths call fatal reporting helpers, so mapping and file-IO tests are important for validation.
- Successful integration with `sanitizer_procmaps` and shadow-memory initialization is a strong implicit signal that the mapping APIs behave correctly.
