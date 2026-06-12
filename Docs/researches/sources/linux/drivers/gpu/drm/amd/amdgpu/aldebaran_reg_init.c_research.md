# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/aldebaran_reg_init.c

## Purpose
`aldebaran_reg_init.c` initializes Aldebaran register base-offset tables in `adev->reg_offset`. These offsets let generic register access macros map a hardware IP block and instance to the correct MMIO offset table.

## Important APIs/Data Structures
- Public entry point: `aldebaran_reg_base_init(struct amdgpu_device *adev)`.
- `adev->reg_offset[MAX_HWIP][HWIP_MAX_INSTANCE]` stores pointers to per-IP register base arrays.
- Included generated/static base tables include `GC_BASE`, `HDP_BASE`, `MMHUB_BASE`, `ATHUB_BASE`, `NBIO_BASE`, `MP0_BASE`, `MP1_BASE`, `DF_BASE`, `OSSSYS_BASE`, `SDMA0_BASE` through `SDMA4_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, and `VCN_BASE`.

## Control Flow
The function loops from instance `0` to `MAX_INSTANCE - 1` and assigns each supported `*_HWIP` slot in `adev->reg_offset` to the corresponding `*_BASE.instance[i]` array. It returns `0` after all pointers are installed.

## Dependencies
The file depends on `amdgpu.h`, `soc15.h`, `soc15_common.h`, and `aldebaran_ip_offset.h`. The offset definitions come from the Aldebaran IP offset header, while the destination table belongs to `struct amdgpu_device`.

## Integration Points
This is used during Aldebaran ASIC setup before register macros and IP block code rely on `adev->reg_offset`. It supports GFX, memory hub, SDMA, NBIO, SMU, thermal, UMC, and video register access through the same AMDGPU register addressing model.

## Risks
- Missing an IP base entry will make later register access for that block invalid.
- The code assumes every listed base table has `MAX_INSTANCE` entries.
- It stores pointers into static offset tables with casts to `uint32_t *`; incompatible generated table layout changes would be dangerous.
- Only driver-needed IP blocks are initialized, so new users must ensure their HWIP is added here.

## Test/Build Signals
Build signal is successful compile with `aldebaran_ip_offset.h` definitions. Runtime signals are successful register reads/writes through `RREG32`-style paths for Aldebaran IP blocks and absence of bad-offset failures during ASIC init.
