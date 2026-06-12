# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_platform.h

## Purpose
This header defines NSan's shadow-memory layout, value-type encoding, and platform mapping constants.

## Important APIs/Data Structures
Important constants include `kShadowScale`, `kValueSizeSizeBits`, and `ValueType` values for unknown, float, double, and x86 fp80. The `Mapping` struct defines x86_64 address constants for application, allocator, shadow memory, shadow type memory, and the shadow mask. Inline accessors include `AppAddr`, `AllocatorAddr`, `ShadowAddr`, `TypesAddr`, and `ShadowMask`.

## Control Flow
The header has compile-time platform selection. Only `__x86_64__` is supported; other platforms trigger a preprocessor error. Mapping accessors dispatch through template helpers and a `MappingType` enum.

## Dependencies
The file assumes sanitizer integer types and `ALWAYS_INLINE` are available from includers, notably `nsan.h`.

## Integration Points
`nsan.h` uses these constants to calculate shadow and type addresses. `nsan_allocator.cpp` uses `Mapping::kHeapMemBeg` as allocator space. `__nsan_init` reserves memory from `TypesAddr()` up to `AllocatorAddr()`.

## Risks
Address layout is fundamental runtime ABI. Any collision with application, kernel, allocator, or shadow regions breaks the sanitizer. The file currently supports only x86_64, so build-system gating must prevent unsupported targets.

## Test/Build Signals
Unsupported architectures fail at compile time. Runtime startup validates mapping indirectly when `MmapFixedNoReserve(TypesAddr(), AllocatorAddr() - TypesAddr())` succeeds and shadow address calculations work.
