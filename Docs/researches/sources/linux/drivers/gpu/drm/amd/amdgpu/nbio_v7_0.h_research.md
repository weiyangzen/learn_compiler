# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.h

## Purpose

This header exposes the NBIO 7.0 HDP flush table and NBIO callback table.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v7_0_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v7_0_funcs`
- Include guard `__NBIO_V7_0_H__`

## Control Flow

There is no runtime control flow. It is a declaration-only interface for objects defined in `nbio_v7_0.c`.

## Dependencies

- Includes `soc15_common.h`.
- Requires the NBIO 7.0 implementation to be linked.

## Integration Points

- Used by version selection code to bind `adev->nbio.funcs`.
- Allows common HDP flush code to reference NBIO 7.0 masks.

## Risks

- No RAS declarations are exposed for this generation.
- Consumers must avoid selecting this table for later NBIO 7.x variants with different register maps.

## Test/Build Signals

- Build/link should resolve both declared symbols.
- Runtime setup should confirm NBIO 7.0 devices install this table and later variants do not accidentally reuse it.
