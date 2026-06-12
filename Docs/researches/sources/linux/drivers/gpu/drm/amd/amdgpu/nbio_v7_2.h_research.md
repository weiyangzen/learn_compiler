# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.h

## Purpose

This header declares NBIO 7.2 HDP flush and callback objects for AMDGPU setup code.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v7_2_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v7_2_funcs`
- Include guard `__NBIO_V7_2_H__`

## Control Flow

The header is declaration-only and has no runtime branches.

## Dependencies

- Includes `soc15_common.h`.
- Depends on `nbio_v7_2.c` to define the declared objects.

## Integration Points

- Used by common NV setup to install NBIO 7.2 callbacks.
- Supplies the versioned HDP flush table to common flush handling.

## Risks

- No RAS object is declared here.
- Devices with closely related but not identical NBIO 7.x register layouts must select the correct versioned header.

## Test/Build Signals

- Link checks should resolve both exported symbols.
- ASIC selection tests should verify NBIO 7.2-compatible devices install this callback table.
