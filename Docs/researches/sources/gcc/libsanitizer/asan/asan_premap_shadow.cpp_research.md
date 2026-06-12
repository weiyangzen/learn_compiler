# Research: sources/gcc/libsanitizer/asan/asan_premap_shadow.cpp

## Purpose
Implements shadow-memory pre-mapping using an ifunc resolver for targets where ASan wants shadow reserved before normal runtime relocation and initialization, notably Android/ARM configurations controlled by `ASAN_PREMAP_SHADOW`.

## Important APIs/data structures
- `PremapShadowSize()`: conservative upper bound for required shadow bytes.
- `PremapShadow()`: reserves shadow memory with extra alignment constraints.
- `PremapShadowFailed()`: detects ifunc/resolver failure cases.
- Exported resolver `__asan_premap_shadow()` and ifunc symbol `__asan_shadow()`.

## Control flow
At load time, the ifunc resolver `__asan_premap_shadow` may be invoked before ordinary relocation completes. It lazily caches the premapped shadow base in a local static and returns that address as the effective implementation address of `__asan_shadow`. `PremapShadowFailed` later checks whether the symbol resolved to zero or the resolver itself, which indicates older Android/ifunc failure behavior. The runtime can then decide whether to fall back to ordinary dynamic mapping.

## Dependencies
- `asan_mapping.h` for `ASAN_PREMAP_SHADOW`, `ASAN_SHADOW_SCALE`, and `kHighMemEnd`.
- `asan_premap_shadow.h`.
- `sanitizer_common/sanitizer_posix.h` for `MapDynamicShadow`, granularity, and virtual-address helpers.

## Integration points
- Consumed by `asan_linux.cpp`, which uses `PremapShadowFailed` and `FindPremappedShadowStart` when choosing the final shadow base.
- Exposes `__asan_shadow` as a special symbol whose address represents the mapped shadow region.

## Risks
- The file explicitly avoids external-symbol access because it may run in an unrelocated binary; violating that rule would break very early startup.
- ifunc behavior is platform/toolchain-sensitive, and comments mention Android KitKat quirks.

## Test/build signals
- Only compiled when `ASAN_PREMAP_SHADOW` is enabled, making target selection the main build signal.
- Successful early shadow mapping on premap-enabled platforms validates this path.
