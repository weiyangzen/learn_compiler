# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/arct_reg_init.c

## Purpose
`arct_reg_init.c` initializes Arcturus register base-offset tables in `adev->reg_offset`, enabling generic SOC15 register access macros to locate per-IP, per-instance MMIO offsets.

## Important APIs/Data Structures
- Public entry point: `arct_reg_base_init(struct amdgpu_device *adev)`.
- Destination table: `adev->reg_offset[MAX_HWIP][MAX_INSTANCE]`.
- Source tables come from `arct_ip_offset.h`, including GC, HDP, MMHUB, ATHUB, NBIF0, MP0, MP1, UVD, DF, OSSSYS, SDMA0-SDMA7, SMUIO, THM, UMC, and RSMU bases.

## Control Flow
The function loops over every `MAX_INSTANCE` slot and assigns each supported `*_HWIP` entry in `adev->reg_offset` to the corresponding generated base table instance. It returns `0` after all pointers are installed.

## Dependencies
It includes `amdgpu.h`, `soc15.h`, `soc15_common.h`, and `arct_ip_offset.h`. It relies on generated offset-table layout matching the `adev->reg_offset` pointer model.

## Integration Points
Arcturus ASIC initialization calls this before IP blocks use SOC15 register access helpers. GFX, memory hub, SDMA, NBIO, SMU, thermal, UMC, video, and RSMU code depend on these offsets for register reads and writes.

## Risks
- A missing or wrong base table causes later register access to target invalid offsets.
- The file initializes only blocks needed by the driver; new Arcturus block users must add their HWIP mapping.
- Casts to `uint32_t *` assume generated base-table types remain layout-compatible.

## Test/Build Signals
Build signals are successful compilation against `arct_ip_offset.h` table names. Runtime signals include successful Arcturus ASIC init and valid `RREG32_SOC15`/`WREG32_SOC15` access for the initialized IP blocks.
