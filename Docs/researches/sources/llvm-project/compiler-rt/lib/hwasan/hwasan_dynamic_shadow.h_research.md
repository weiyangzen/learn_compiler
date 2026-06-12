# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_dynamic_shadow.h

## Purpose
This private header declares the HWASan dynamic shadow reservation interface. It separates platform-specific shadow discovery from the core runtime initializer.

## Important APIs/Data Structures
The API consists of `__hwasan::FindDynamicShadowStart(uptr shadow_size_bytes)` and `__hwasan::InitShadowGOT()`. Both use sanitizer `uptr` types.

## Control Flow
The header has no executable control flow. Callers use `InitShadowGOT` before static initialization paths that need Android ifunc/GOT setup, and use `FindDynamicShadowStart` when selecting the dynamic shadow base.

## Dependencies
It includes `sanitizer_common/sanitizer_internal_defs.h` for integer types and lives in namespace `__hwasan`.

## Integration Points
`hwasan.cpp`, `hwasan_linux.cpp`, and `hwasan_dynamic_shadow.cpp` are the direct integration points. The declarations are part of the startup path for shadow setup.

## Risks
The header name guard still references premap shadow naming, reflecting historical implementation detail. The functions are startup-critical; signature changes require synchronized updates in platform initialization.

## Test/Build Signals
Build success validates declarations against implementation. Runtime startup tests validate that callers can resolve shadow base setup through these APIs.
