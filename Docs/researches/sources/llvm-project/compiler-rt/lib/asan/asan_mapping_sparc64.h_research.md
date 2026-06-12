# Research: sources/llvm-project/compiler-rt/lib/asan/asan_mapping_sparc64.h

## Purpose
This header supplies SPARC64-specific ASan shadow mapping for the 52-bit virtual memory layout.

## Important APIs/Data Structures
It defines `VMA_BITS`, `HIGH_BITS`, SPARC64 versions of `MEM_TO_SHADOW` and `SHADOW_TO_MEM`, low/high memory and shadow bounds, shadow gap bounds, and inline classifiers for low/high memory, shadow, and gaps. `ShadowToMemSparc64` restores high address bits.

## Control Flow
The mapping shifts away the high sign-extension bits before applying the normal ASan shadow scale, making low and high VM halves contiguous for shadow calculations. `ShadowToMemSparc64` shifts back and restores high bits for addresses above the SPARC64 split.

## Dependencies
It is included only from `asan_mapping.h` for 64-bit SPARC. It relies on `ASAN_SHADOW_SCALE`, `ASAN_SHADOW_OFFSET`, `kHighMemEnd`, `uptr`, and profiling macros defined there.

## Integration Points
All generic mapping helpers in `asan_mapping.h` use these SPARC-specific macros and classifiers when building for SPARC64.

## Risks
The mapping is tailored to SPARC-T4 and later 52-bit VM assumptions. Incorrect high-bit restoration would misreport addresses or poison the wrong shadow.

## Test/Build Signals
Compile-time `static_assert`s validate representative inverse mappings. SPARC64 runtime tests should cover low/high memory poisoning and shadow gap classification.
