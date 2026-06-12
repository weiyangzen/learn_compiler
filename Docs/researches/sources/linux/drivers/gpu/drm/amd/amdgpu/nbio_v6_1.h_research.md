# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.h

## Purpose

This header declares the NBIO 6.1 HDP flush mask table and callback table for use by AMDGPU ASIC setup.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v6_1_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v6_1_funcs`
- Include guard `__NBIO_V6_1_H__`

## Control Flow

The header has no runtime control flow. It provides symbol declarations for the implementation in `nbio_v6_1.c`.

## Dependencies

- Includes `soc15_common.h` for struct declarations.
- Depends on the matching implementation object for definitions.

## Integration Points

- Used by ASIC selection code that installs NBIO 6.1 operations into `adev->nbio.funcs`.
- Exposes HDP flush masks to common flush logic.

## Risks

- No RAS symbol is declared, so any RAS support for this generation must be wired elsewhere.
- Wrong version selection would bind NBIO 6.1 register offsets to incompatible hardware.

## Test/Build Signals

- Link tests should catch missing `nbio_v6_1_funcs` or `nbio_v6_1_hdp_flush_reg`.
- Device initialization should confirm the callback table is selected only for NBIO 6.1-compatible hardware.
