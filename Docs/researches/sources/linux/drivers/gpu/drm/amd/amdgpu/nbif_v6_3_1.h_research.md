# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.h

## Purpose

This header exposes the NBIF 6.3.1 implementation objects to the rest of AMDGPU. It is the small public interface that lets ASIC selection code install NBIF 6.3.1 HDP flush masks, NBIO callbacks, and NBIF RAS callbacks.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbif_v6_3_1_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbif_v6_3_1_funcs`
- `extern struct amdgpu_nbio_ras nbif_v6_3_1_ras`
- Include guard `__NBIO_V6_3_1_H__`

## Control Flow

The header has no runtime control flow. It participates in compile-time wiring by declaring objects defined in `nbif_v6_3_1.c`; platform initialization code can include this header and assign those objects to device fields.

## Dependencies

- Includes `soc15_common.h`, which provides the declarations for SOC15 NBIO-related structures used by the externs.
- Depends on the matching C file to provide definitions for all declared symbols.

## Integration Points

- Used by ASIC/IP version selection code that needs NBIF 6.3.1 `amdgpu_nbio_funcs`.
- Links the NBIF 6.3.1 RAS implementation into `adev->nbio.ras`.
- Links HDP flush register masks into common HDP flush logic.

## Risks

- The include guard uses an `NBIO` name for an `nbif` file, which is harmless but can be confusing during versioned-header maintenance.
- Any signature drift in `struct amdgpu_nbio_funcs`, `struct nbio_hdp_flush_reg`, or `struct amdgpu_nbio_ras` must be reflected in the C definition, not this header.
- Missing inclusion by ASIC setup code would leave the NBIF 6.3.1 implementation unreachable even though it builds.

## Test/Build Signals

- Build should catch unresolved externs if `nbif_v6_3_1.c` is omitted from the object list.
- Compile coverage should ensure `soc15_common.h` supplies the needed type declarations.
- Runtime bring-up for IPs selecting this header should confirm the exported callback table is installed.
