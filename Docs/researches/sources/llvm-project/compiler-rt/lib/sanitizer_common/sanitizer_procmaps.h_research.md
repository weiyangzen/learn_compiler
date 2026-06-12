# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps.h

## Purpose
Declares the shared process-memory-map abstraction used by sanitizer runtimes on Linux, BSD, Apple, Solaris, Haiku, and Fuchsia. It lets higher layers iterate mapped regions, derive loaded modules, and parse numeric fields from platform map formats without depending directly on `/proc`, Mach-O, Zircon, or other OS APIs.

## Important APIs/Data Structures
- `MemoryMappedSegment` is the per-mapping record: `start`, `end`, `offset`, caller-owned `filename`, `protection`, `arch`, and `uuid`.
- Protection constants encode read, write, execute, and shared permissions.
- `MemoryMappingLayoutBase` provides the virtual interface for `Next`, `Error`, and `Reset`.
- `MemoryMappingLayout` owns platform-specific `MemoryMappingLayoutData`, supports optional cached maps, and exposes `DumpListOfModules`.
- `GetCodeRangeForFile`, `IsDecimal`, `ParseDecimal`, `IsHex`, and `ParseHex` are shared helpers declared for implementation files.

## Control Flow
A caller constructs `MemoryMappingLayout`, optionally enabling cache use. It repeatedly calls `Next` with a `MemoryMappedSegment` whose filename buffer is caller-owned. `DumpListOfModules` resets iteration and groups executable/writable address ranges into `LoadedModule` records via `MemoryMappedSegment::AddAddressRanges`.

## Dependencies
The header includes sanitizer platform selection plus common runtime, internal definitions, and platform data headers for Fuchsia, Linux, macOS, and mutex support. It depends on `LoadedModule`, `InternalMmapVectorNoCtor`, `ModuleArch`, and `MemoryMappingLayoutData` supplied elsewhere in sanitizer_common.

## Integration Points
ASan, TSan, LSan, and symbolizer code consume this API to map PCs to modules, find code ranges, enumerate loaded images, and build leak-checking or suppression context. Platform `.cpp` files provide the concrete `Next`, constructor, destructor, and cache behavior.

## Risks
The destructor is intentionally non-virtual, so callers must not delete through `MemoryMappingLayoutBase`. Filename ownership stays with the caller, so bad buffer sizes can truncate names. Platform-specific data is hidden in `MemoryMappingLayoutData`, making ABI and macro configuration important.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling.
