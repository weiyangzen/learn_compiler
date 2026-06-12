# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.h

## Purpose
This header exposes the JPEG v5.0.1 IP block descriptor and supplies local register constants needed by `jpeg_v5_0_1.c` for JRBC ring pointer/status access, JMI stall/drop reset sequencing, core reset control, RRMT detection, and JPEG RAS sub-block enumeration.

## Important APIs/data structures
The only external symbol is `jpeg_v5_0_1_ip_block`, a `const struct amdgpu_ip_block_version` consumed by device IP discovery and initialization code. The header defines per-ring `regUVD_JRBC*_UVD_JRBC_RB_WPTR`, `STATUS`, and `RPTR` offsets with base indices, plus JMI client stall and clean status registers. `enum amdgpu_jpeg_v5_0_1_sub_block` enumerates `JPEG0`, `JPEG1`, and `MAX_SUB_BLOCK` for poison status queries.

## Control flow
There is no executable control flow in the header. Its constants are used by the C file during software initialization for pitch-register mapping, during runtime ring pointer reads/writes, during idle polling, and during per-core stall reset.

## Dependencies
The header assumes the AMDGPU IP block type is already visible to users that include it. It complements generated VCN 5.0 offset and mask headers rather than replacing them; the local constants cover offsets that the implementation needs directly.

## Integration points
The IP block export is the integration point with the AMDGPU IP table. The JRBC offset constants integrate with `SOC15_REG_OFFSET1` and `WREG32_SOC15_OFFSET` accessors. The RAS enum integrates with `jpeg_v5_0_1_query_poison_by_instance`, which maps sub-block values to JPEG RAS status registers.

## Risks
The register offsets are hand-maintained and must remain aligned with the hardware generation. A mismatch in ring offset or base-index values would affect ring pointer access, fence progress, reset handling, or register dumps. The include guard and enum names are versioned, so copy-forward changes need careful renaming.

## Test/build signals
Successful build of `jpeg_v5_0_1.c` is the main signal. Runtime confidence comes indirectly from decode ring tests, fence interrupts, ring reset behavior, RRMT capability detection through `regVCN_RRMT_CNTL`, and RAS poison status reporting using the declared sub-block enum.
