# Research: sources/linux/drivers/gpu/drm/msm/adreno/a4xx_gpu.h

## Purpose

This header defines the Adreno A4xx private GPU wrapper and exports the A4xx function table. It provides the type needed by the A4xx implementation to carry OCMEM state alongside the shared Adreno GPU object.

## Important APIs/Data Structures

- `struct a4xx_gpu` embeds `struct adreno_gpu base`.
- `struct adreno_ocmem ocmem` stores OCMEM allocation metadata used for GMEM base programming.
- `to_a4xx_gpu(x)` converts an `adreno_gpu *` to the generation wrapper.
- `a4xx_gpu_funcs` is the dispatch table implemented in `a4xx_gpu.c`.

## Control Flow

No functions execute in this header. The type participates in initialization when `a4xx_gpu_init()` allocates it, in hardware setup when `a4xx_hw_init()` uses `ocmem.base`, and in destruction when `a4xx_destroy()` cleans up OCMEM and frees the wrapper.

## Dependencies

The header includes `adreno_gpu.h` for common types and `a4xx.xml.h` for register definitions. It undefines `ROP_COPY` and `ROP_XOR` to avoid namespace collisions from indirect framebuffer includes.

## Integration Points

The catalog references `a4xx_gpu_funcs`. The implementation relies on `container_of()` layout through `to_a4xx_gpu()`. Shared Adreno and MSM code operate on embedded base pointers while A4xx-specific code retrieves the wrapper to access OCMEM.

## Risks

The embedded base must remain the first member for casts to be correct. OCMEM is present for all A4xx objects in this implementation, so any future device that does not require or support OCMEM would need implementation changes, not just header changes.

## Test/Build Signals

Compilation validates the type and function-table declarations. Runtime validation is indirect through A4xx probe, OCMEM allocation, GMEM base programming, and cleanup during driver removal or failed initialization.
