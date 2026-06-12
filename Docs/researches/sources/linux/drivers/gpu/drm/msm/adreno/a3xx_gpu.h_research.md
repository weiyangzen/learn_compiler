# Research: sources/linux/drivers/gpu/drm/msm/adreno/a3xx_gpu.h

## Purpose

This header defines the A3xx-specific GPU wrapper and exports the A3xx function table. It exists so the A3xx implementation and catalog can share the generation type while still embedding the common Adreno GPU object.

## Important APIs/Data Structures

- `struct a3xx_gpu` embeds `struct adreno_gpu base`.
- `struct adreno_ocmem ocmem` stores optional OCMEM allocation state for GPUs that use OCMEM as GMEM backing.
- `to_a3xx_gpu(x)` casts an `adreno_gpu *` back to the A3xx wrapper.
- `a3xx_gpu_funcs` is the exported dispatch table implemented by `a3xx_gpu.c`.

## Control Flow

The header has no executable control flow, but it enables `a3xx_gpu_init()` to allocate one object containing both common and generation-specific state. `a3xx_hw_init()` reads the `ocmem` field to program the GMEM base when OCMEM is available. Destruction uses the same wrapper to clean up OCMEM before freeing the allocation.

## Dependencies

The header depends on `adreno_gpu.h` for shared GPU and OCMEM types, and on `a3xx.xml.h` for A3xx register/packet constants. It undefines `ROP_COPY` and `ROP_XOR` to avoid conflicting definitions from indirectly included framebuffer headers.

## Integration Points

`a3xx_catalog.c` references `a3xx_gpu_funcs`, while `a3xx_gpu.c` uses `to_a3xx_gpu()` for OCMEM access. The embedded `adreno_gpu` layout is the key integration contract with common code; the common framework receives only `struct msm_gpu *` or `struct adreno_gpu *` and the generation code recovers its private wrapper as needed.

## Risks

The header is small, but its layout is ABI-like within the driver: changing the embedded `base` position would break `container_of()` casts. The OCMEM field is meaningful only for some A3xx devices, so implementation code must continue checking chip support and allocation status before programming OCMEM-derived addresses.

## Test/Build Signals

Compilation confirms the type relationships and register include dependencies. Runtime validation is indirect: A330/A305B should allocate and release OCMEM successfully, while other A3xx chips should operate with an unused `ocmem` field. No standalone tests exist for this header.
