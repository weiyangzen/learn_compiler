# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.h

## Purpose

This header declares the NBIO 2.3 public objects used by AMDGPU ASIC setup: the HDP flush mask table and the NBIO operations table.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v2_3_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v2_3_funcs`
- Include guard `__NBIO_V2_3_H__`

## Control Flow

The header has no runtime logic. It enables other translation units to bind NBIO 2.3-specific data and callbacks defined in `nbio_v2_3.c`.

## Dependencies

- Includes `soc15_common.h` for the relevant struct declarations.
- Requires the matching C object to define the declared symbols.

## Integration Points

- Included by `nv.h` and `nv.c`-related setup paths for Navi-class devices using NBIO 2.3 callbacks.
- The callback table integrates with `adev->nbio.funcs`; the HDP table integrates with common HDP flush handling.

## Risks

- The header does not expose any RAS object, so NBIO 2.3 RAS support is not wired through this interface.
- Consumers must include the right versioned header; using this table for a nearby NBIO generation would select wrong registers.

## Test/Build Signals

- Link tests should catch missing `nbio_v2_3_funcs` or `nbio_v2_3_hdp_flush_reg` definitions.
- Device bring-up should confirm the expected NBIO version selects this header's symbols.
