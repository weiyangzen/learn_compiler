# Research: sources/gcc/libsanitizer/hwasan/hwasan_mapping.h

## Purpose
This header defines the abstract HWASan memory map and the inline conversions between application memory and shadow memory.

## Important APIs/Data Structures
Important constants are `kShadowScale` and `kShadowAlignment`. Important globals declared here are the low/high memory and shadow bounds. Key inline APIs are `GetShadowOffset`, `MemToShadow`, `ShadowToMem`, `MemToShadowSize`, and `MemIsShadow`; the header also declares platform-implemented `MemIsApp` and allocator-facing `GetAliasRegionStart`.

## Control Flow
The file has no runtime branching beyond `GetShadowOffset`, which returns zero on Fuchsia and the dynamic shadow base elsewhere. All other helpers are deterministic arithmetic on addresses and sizes.

## Dependencies
It depends on `sanitizer_internal_defs.h` and `hwasan_interface_internal.h` for the exported dynamic shadow base symbol.

## Integration Points
This header is used pervasively across the runtime: access checks read shadow bytes through `MemToShadow`, platform startup computes ranges with these helpers, allocator tagging uses `MemToShadowSize`, and diagnostics use `ShadowToMem`.

## Risks
These conversions are foundational. If `kShadowScale` or `GetShadowOffset` semantics change without synchronized compiler/runtime updates, all tag reads and writes become invalid.

## Test/Build Signals
The commented example layouts for Linux and Android are useful design signals. Any shadow-range assertions or printed layouts in platform code indirectly validate the formulas here.
