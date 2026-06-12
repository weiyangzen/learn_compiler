# Research: sources/gcc/libsanitizer/hwasan/hwasan_dynamic_shadow.cpp

## Purpose
This file implements the platform-specific logic for reserving dynamic shadow memory and, on Android, handling the special ifunc-based premapped shadow mechanism needed before normal relocation/runtime services are available.

## Important APIs/Data Structures
The exported APIs are `FindDynamicShadowStart(uptr shadow_size_bytes)` and `InitShadowGOT()`. On Android, additional internal helpers include `PremapShadowSize`, `PremapShadow`, `IsPremapShadowAvailable`, `FindPremappedShadowStart`, and the ifunc resolver `__hwasan_premap_shadow`.

## Control Flow
On Android, the code first avoids external symbol access, computes a conservative premapped shadow size, and exposes `__hwasan_shadow` as an ifunc whose address resolves to the mapped shadow region. `InitShadowGOT()` eagerly resolves the GOT slot for that ifunc before other resolvers touch it. `FindDynamicShadowStart()` either reuses the premapped region or falls back to `MapDynamicShadow`. On Fuchsia, only a no-op `InitShadowGOT()` remains because shadow setup comes from platform support. On other platforms, `FindDynamicShadowStart()` either uses aliasing-mode shadow-and-alias mapping or generic dynamic shadow mapping.

## Dependencies
It depends on `hwasan_mapping.h`, thread-list helpers for alias-space sizing, `sanitizer_common` mapping helpers, ELF relocation structures, and platform macros.

## Integration Points
`hwasan.cpp` calls `InitShadowGOT()` during static init and uses `FindDynamicShadowStart()` during normal Linux shadow initialization. The global symbol `__hwasan_shadow` is part of the startup ABI between early runtime code and the mapped shadow region.

## Risks
This code runs in extremely constrained startup contexts. Android comments explicitly warn against touching external symbols or libc. GOT/ifunc mistakes here would break the process before normal diagnostics are available. Aliasing mode also adds nontrivial address-space layout assumptions.

## Test/Build Signals
Signals include the Android `ifunc("__hwasan_premap_shadow")` declaration, weak relocation symbols `__rela_iplt_start/end`, and the non-Android aliasing branch calling `MapDynamicShadowAndAliases`. Platform-specific compilation success is itself a strong signal.
