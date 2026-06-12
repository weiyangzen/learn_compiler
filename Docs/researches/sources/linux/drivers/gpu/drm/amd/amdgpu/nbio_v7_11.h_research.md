# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.h

## Purpose

This header declares NBIO 7.11 HDP flush and callback objects, plus a RAS function object intended for NBIO 7.11 integration.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v7_11_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v7_11_funcs`
- `extern const struct amdgpu_nbio_ras_funcs nbio_v7_11_ras_funcs`
- Include guard `__NBIO_V7_11_H__`

## Control Flow

The header has no runtime logic. It declares objects for device setup code to bind at compile/link time.

## Dependencies

- Includes `soc15_common.h`.
- Depends on implementation files to define the declared NBIO and RAS symbols.

## Integration Points

- Used by ASIC/IP setup code for NBIO 7.11 function-table installation.
- HDP flush code can consume `nbio_v7_11_hdp_flush_reg`.
- RAS integration may reference `nbio_v7_11_ras_funcs` if provided elsewhere.

## Risks

- In the listed source set, `nbio_v7_11.c` defines the HDP and NBIO function symbols but not `nbio_v7_11_ras_funcs`; if no other allowed file defines it, this declaration can point to a missing implementation.
- The RAS type differs from `struct amdgpu_nbio_ras` used by several neighboring headers, so consumers must use the correct interface.

## Test/Build Signals

- Link checks should confirm whether `nbio_v7_11_ras_funcs` is defined in the complete build.
- Compile coverage should verify the struct type is available through included common headers.
