# Research: sources/llvm-project/compiler-rt/lib/asan/asan_premap_shadow.cpp

## Purpose
Premaps ASan shadow memory through an ELF ifunc resolver for configurations using `ASAN_PREMAP_SHADOW`, allowing shadow reservation very early, even before normal relocation is complete.

## Important APIs/Data Structures
Defines `PremapShadowSize`, `PremapShadow`, `PremapShadowFailed`, the resolver `__asan_premap_shadow`, and the ifunc symbol `__asan_shadow`.

## Control Flow
`PremapShadowSize` computes a conservative shadow size from maximum virtual address and shadow scale, rounded to mmap granularity. The resolver maps dynamic shadow once and returns that address as the target of `__asan_shadow`. `PremapShadowFailed` detects null or resolver-equal addresses, including old Android ifunc behavior.

## Dependencies
Uses `asan_mapping.h`, `asan_premap_shadow.h`, and sanitizer POSIX mapping helpers such as `MapDynamicShadow`.

## Integration Points
Used by dynamic shadow mapping and startup code that can reference `__asan_shadow` as the shadow base. It interacts with platform loaders that support ifunc.

## Risks
The file explicitly cannot access external symbols from unrelocated code. Any added dependency could break early resolver execution. Ifunc behavior differs on old Android systems.

## Test/Build Signals
Compile-gated by `ASAN_PREMAP_SHADOW`. Tests need ifunc-capable targets and should validate one-time mapping, correct alignment, and failure detection on unsupported loader behavior.
