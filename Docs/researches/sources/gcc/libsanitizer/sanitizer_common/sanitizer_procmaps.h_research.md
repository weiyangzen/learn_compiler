# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps.h

## Purpose
This header defines the cross-platform interface for enumerating a process's memory mappings inside sanitizer runtimes. It gives ASan/TSan/common symbolization code one abstraction over Linux, BSD, Apple, Solaris, Haiku, and Fuchsia mapping sources.

## Important APIs/Data Structures
`MemoryMappedSegment` carries one mapping's address range, file offset, pathname buffer, protection flags, architecture, and UUID. `MemoryMappingLayoutBase` and `MemoryMappingLayout` define the iterator surface through `Next`, `Reset`, `Error`, `CacheMemoryMappings`, and `DumpListOfModules`; helper parsers `ParseDecimal`/`ParseHex` support text-backed map formats.

## Control Flow
Consumers construct `MemoryMappingLayout`, repeatedly call `Next`, and pass populated `MemoryMappedSegment` objects into higher-level code such as `DumpListOfModules`. Platform files provide the actual constructor/reset/iteration behavior, while the shared type routes segments into `LoadedModule` ranges through `AddAddressRanges`.

## Dependencies
The file is gated by `SANITIZER_*` platform macros and pulls in common runtime types, mutexes, and platform headers such as `sanitizer_linux.h`, `sanitizer_mac.h`, and `sanitizer_fuchsia.h`. It depends on external definitions like `LoadedModule`, `ModuleArch`, `MemoryMappingLayoutData`, and `ProcSelfMapsBuff`.

## Integration Points
The main integration seam is module discovery for symbolization and backtrace printing: `DumpListOfModules` and `GetCodeRangeForFile` feed later symbolizer lookups. The address/protection model is also reused by process-map validation and memory profiling code.

## Risks
`MemoryMappedSegment::filename` is caller-owned, so iteration code must respect `filename_size` exactly. The class intentionally avoids a virtual destructor for link-compatibility reasons, which means users must not delete through the base type.

## Test/Build Signals
Compilation is entirely platform-gated; unsupported targets never see these declarations. Correctness is indirectly exercised when symbolization, loaded-module dumping, or process-map parsing succeeds on each platform backend.
