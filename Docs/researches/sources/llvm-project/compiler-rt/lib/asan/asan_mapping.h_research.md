# Research: sources/llvm-project/compiler-rt/lib/asan/asan_mapping.h

## Purpose
This header defines ASan shadow-memory layout constants, platform-specific shadow offsets, and address conversion helpers.

## Important APIs/Data Structures
It defines `ASAN_SHADOW_SCALE`, `ASAN_SHADOW_OFFSET`, `ASAN_SHADOW_GRANULARITY`, region boundary macros (`kLowMem*`, `kLowShadow*`, `kHighMem*`, `kHighShadow*`, shadow gaps, optional mid regions), and helpers `MemToShadowSize`, `AddrIsInMem`, `MemToShadow`, `AddrIsInShadow`, `ShadowToMem`, `AddrIsAlignedByGranularity`, and `AddressIsPoisoned`.

## Control Flow
Preprocessor branches choose constant or dynamic shadow offset by platform, architecture, word size, and OS. Inline helpers classify addresses into memory, shadow, or gaps, stripping MTE tags where needed. `AddressIsPoisoned` maps an application byte to shadow and interprets partial-addressability values.

## Dependencies
It depends on sanitizer platform macros and, for C++, `asan_internal.h`. SPARC64 includes `asan_mapping_sparc64.h`.

## Integration Points
Nearly every ASan subsystem uses this mapping for poisoning, checking, allocator layout, shadow initialization, and reports. Platform files initialize `kHighMemEnd` and optional mid ranges.

## Risks
Mappings are architecture-critical; bad offsets can overlap application memory, shadow, or loader mappings. Dynamic-offset platforms depend on startup initialization before use.

## Test/Build Signals
Mapping tests should validate region classification, MemToShadow/ShadowToMem inverses, dynamic shadow setup, MTE tag stripping, and architecture-specific layouts.
