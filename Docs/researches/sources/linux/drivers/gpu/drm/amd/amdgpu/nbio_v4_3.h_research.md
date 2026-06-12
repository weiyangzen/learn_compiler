# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.h

## Purpose

This header exports the NBIO 4.3 HDP flush table, normal and SR-IOV NBIO callback tables, and NBIO RAS callbacks to the rest of AMDGPU.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v4_3_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v4_3_funcs`
- `extern const struct amdgpu_nbio_funcs nbio_v4_3_sriov_funcs`
- `extern struct amdgpu_nbio_ras nbio_v4_3_ras`
- Include guard `__NBIO_V4_3_H__`

## Control Flow

There is no runtime control flow. The header provides compile-time linkage to implementation objects in `nbio_v4_3.c`.

## Dependencies

- Includes `soc15_common.h` for NBIO-related struct declarations.
- Requires `nbio_v4_3.c` to be built for all extern symbols.

## Integration Points

- ASIC setup can choose `nbio_v4_3_funcs` for bare-metal/PF and `nbio_v4_3_sriov_funcs` for SR-IOV VF behavior.
- RAS setup can attach `nbio_v4_3_ras` for ATHUB error-event handling.
- HDP flush code can use `nbio_v4_3_hdp_flush_reg`.

## Risks

- The header exposes two function tables with different doorbell behavior; incorrect selection can either overprogram VF-owned registers or skip required PF programming.
- RAS symbol availability depends on the implementation file and matching RAS structure definitions in common headers.

## Test/Build Signals

- Link coverage should ensure all four extern symbols are defined.
- ASIC selection tests should verify the SR-IOV and non-SR-IOV paths select the intended table.
