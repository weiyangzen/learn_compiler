# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.h

## Purpose

This header exposes NBIO 7.9 HDP flush, NBIO callback, and RAS objects.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v7_9_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v7_9_funcs`
- `extern struct amdgpu_nbio_ras nbio_v7_9_ras`
- Include guard `__NBIO_V7_9_H__`

## Control Flow

The header has no runtime logic and only declares symbols defined by `nbio_v7_9.c`.

## Dependencies

- Includes `soc15_common.h`.
- Depends on the NBIO 7.9 implementation for definitions.

## Integration Points

- Allows ASIC setup to install NBIO 7.9 operations and PCIE_BIF RAS callbacks.
- Supplies the HDP flush table for common flush handling.

## Risks

- The RAS object is generation-specific and assumes NBIO 7.9 BIF doorbell interrupt semantics.
- Missing the implementation object would break linkage for all three declarations.

## Test/Build Signals

- Link tests should resolve all three externs.
- Device setup tests should ensure NBIO 7.9 devices bind both function and RAS tables.
