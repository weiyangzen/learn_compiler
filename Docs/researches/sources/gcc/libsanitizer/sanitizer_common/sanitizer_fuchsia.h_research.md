# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_fuchsia.h

## Purpose
This header declares the Fuchsia-only state and hooks that supplement the generic sanitizer common runtime.

## Important APIs/Data Structures
- `extern uptr MainThreadStackBase, MainThreadStackSize`
- `extern sanitizer_shadow_bounds_t ShadowBounds`
- `struct MemoryMappingLayoutData` with an `InternalMmapVector<zx_info_maps_t>` and a current index
- `InitShadowBounds()`
- `EarlySanitizerInit()`

## Control Flow
This is a declaration header. The expected lifecycle is:
- startup populates main-thread metadata
- individual sanitizers call `InitShadowBounds()` when they are ready to use shadow bounds
- optionally define `EarlySanitizerInit()` to run sanitizer-specific early initialization from the common startup hook

## Dependencies
- `sanitizer_platform.h` for `SANITIZER_FUCHSIA`
- `sanitizer_common.h` for `InternalMmapVector` and `uptr`
- Zircon headers for `sanitizer_shadow_bounds_t` and `zx_info_maps_t`

## Integration Points
This header is the contract between Fuchsia platform support and individual sanitizers such as ASan or HWASan. It exposes the startup-time state that other runtime components consult.

## Risks
- `EarlySanitizerInit()` is declared but not defined here; sanitizers that rely on it must provide a matching definition.
- The declarations are entirely Fuchsia-specific, so accidental inclusion on other platforms would be meaningless.

## Test/Build Signals
- Strong platform gating: the content only exists under `SANITIZER_FUCHSIA`.
- The comments around `EarlySanitizerInit()` show that initialization order is important enough to be a supported extension point.
