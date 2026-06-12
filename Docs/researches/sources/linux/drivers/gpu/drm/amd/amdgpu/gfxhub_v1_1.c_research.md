# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c

## Purpose
This file implements XGMI topology discovery for GFXHUB v1.1-era devices. It reads graphics memory-controller registers and fills `adev->gmc.xgmi` with node count, physical node id, and segment size.

## Important APIs/data structures
The exported API is `gfxhub_v1_1_get_xgmi_info(struct amdgpu_device *adev)`. It updates `adev->gmc.xgmi.num_physical_nodes`, `physical_node_id`, and `node_segment_size`. It uses register helpers such as `RREG32_SOC15` and `REG_GET_FIELD`, plus local Aldebaran register aliases for `MC_VM_XGMI_LFB_CNTL` and `MC_VM_XGMI_LFB_SIZE`.

## Control flow
The function first chooses the register names for Aldebaran versus earlier chips. It then selects maximum node limits by `adev->asic_type`: Vega20 allows 4 nodes, Arcturus 8, and Aldebaran 16. Unsupported ASICs return `-EINVAL`. If `PF_MAX_REGION` is nonzero, or the device reports XGMI connected to the CPU, the function records the discovered node count, validates it against the generation maximum, extracts the physical node id, validates that id, and stores the segment size.

## Dependencies
The file depends on `amdgpu.h`, `gfxhub_v1_1.h`, `gc/gc_9_2_1_offset.h`, `gc/gc_9_2_1_sh_mask.h`, and `soc15_common.h`. It also depends on chip identifiers such as `CHIP_VEGA20`, `CHIP_ARCTURUS`, and `CHIP_ALDEBARAN`.

## Integration points
The header exposes this function to other GFXHUB versions. GFXHUB and GMC initialization use the populated XGMI fields to place VRAM/GART apertures and compute per-node offsets.

## Risks
Incorrect chip classification or register field definitions would corrupt XGMI layout. The code treats `PF_MAX_REGION=0` as disabled unless `connected_to_cpu` is set, so firmware or platform reporting changes can affect whether XGMI fields are populated. Invalid register values return `-EINVAL` and can block initialization paths that require topology data.

## Test/build signals
Compilation validates the generation-specific register names and masks. Runtime signals include successful initialization on Vega20, Arcturus, and Aldebaran systems, sane `adev->gmc.xgmi` values, and absence of `-EINVAL` during XGMI discovery.
