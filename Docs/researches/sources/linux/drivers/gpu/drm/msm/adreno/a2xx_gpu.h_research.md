# Research: sources/linux/drivers/gpu/drm/msm/adreno/a2xx_gpu.h

## Purpose

This header defines the private A2xx GPU wrapper type and exposes the A2xx-specific GPU function table and GPUMMU helper entry points. It is the small interface layer between the A2xx implementation files and the shared Adreno/MSM GPU framework.

## Important APIs/Data Structures

- `struct a2xx_gpu` embeds `struct adreno_gpu base`, making it cast-compatible with the common Adreno object.
- `pm_enabled` is present as generation-specific state, although the listed implementation does not actively use it.
- `protection_disabled` records whether CP protected-mode support is disabled, including when legacy firmware is detected during hardware initialization.
- `to_a2xx_gpu(x)` converts an `adreno_gpu *` to `struct a2xx_gpu *`.
- `a2xx_gpu_funcs` is the exported generation dispatch table implemented in `a2xx_gpu.c`.
- `a2xx_gpummu_new()` and `a2xx_gpummu_params()` expose the custom A2xx GPUMMU allocation/configuration code implemented in `a2xx_gpummu.c`.

## Control Flow

The header itself has no executable flow, but it shapes control flow by allowing `a2xx_gpu.c` to allocate a wrapper object, use `to_a2xx_gpu()` for generation-specific fields, and call GPUMMU helper functions during VM creation and hardware init. `a2xx_gpummu_params()` feeds page-table and translation-error addresses into A2xx MMU registers during `a2xx_hw_init()`.

## Dependencies

The header includes `adreno_gpu.h` for shared GPU types and `a2xx.xml.h` for register/packet constants. It undefines `ROP_COPY` and `ROP_XOR` to avoid conflicts from framebuffer-related headers that may be pulled in indirectly.

## Integration Points

Catalog code selects `a2xx_gpu_funcs` through `struct adreno_info`. The shared Adreno core treats `struct a2xx_gpu` as an `adreno_gpu` via embedding. The GPUMMU declarations link A2xx GPU initialization with the A2xx-specific MMU implementation, which differs from later Adreno generations that use `adreno_create_vm()`.

## Risks

Because this header exposes only minimal state, future A2xx-specific behavior may be tempted to reuse fields like `pm_enabled` without checking whether lifecycle initialization exists. The `to_a2xx_gpu()` macro assumes the embedded-base layout remains unchanged. Register namespace conflicts are handled with `#undef`, which is pragmatic but signals fragile include-order interactions.

## Test/Build Signals

Build success confirms that A2xx XML register definitions, `adreno_gpu.h`, and `msm_mmu` declarations line up with the implementation files. There are no standalone tests. Runtime validation comes indirectly through successful A2xx probe, VM creation through `a2xx_gpummu_new()`, and protected-mode behavior controlled through `protection_disabled`.
