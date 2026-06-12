# Research: sources/llvm-project/compiler-rt/lib/tysan/tysan_platform.h

## Purpose
This header defines TypeSanitizer application/shadow memory mappings for supported architectures.

## Important APIs/data structures
It defines architecture-specific `Mapping` types, aarch64 `Mapping39`, `Mapping42`, and `Mapping48`, optional `TYSAN_RUNTIME_VMA`, `vmaSize`, `MappingType`, `MappingImpl`, `MappingArchImpl`, and accessors `ShadowAddr`, `AppAddr`, `AppMask`, and `PtrShift`.

## Control flow
Runtime initialization detects VMA size where required. Mapping accessors select the appropriate compile-time or runtime mapping and return constants used by `shadow_for` and shadow mmap.

## Dependencies
It depends on sanitizer platform macros, `uptr`, `ALWAYS_INLINE`, and debug checks supplied by included sanitizer headers through `tysan.h`.

## Integration points
`tysan.h` uses mapping accessors for shadow pointer computation. `tysan.cpp` uses them to export mapping globals and map shadow memory.

## Risks
Address constants are architecture-sensitive and can collide with application mappings if wrong. aarch64 VMA detection must support only known ranges. Hexagon mapping aliases high app address bits by design, with documented false-positive risk.

## Test/build signals
Builds on unsupported platforms fail intentionally. Runtime initialization on aarch64 validates VMA size and aborts on unsupported ranges.
