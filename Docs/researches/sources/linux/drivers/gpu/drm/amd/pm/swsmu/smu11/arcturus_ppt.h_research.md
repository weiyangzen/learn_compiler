# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.h

## Purpose
This header declares Arcturus-specific PowerPlay support structures and the public function used to install Arcturus PPT callbacks into an SMU context.

## Important APIs/Data Structures
- UMD pstate level constants: `ARCTURUS_UMD_PSTATE_GFXCLK_LEVEL`, `ARCTURUS_UMD_PSTATE_SOCCLK_LEVEL`, and `ARCTURUS_UMD_PSTATE_MCLK_LEVEL`.
- Limits: `MAX_DPM_NUMBER` and `MAX_PCIE_CONF`.
- DPM structs: `arcturus_dpm_level`, `arcturus_dpm_state`, `arcturus_single_dpm_table`, `arcturus_pcie_table`, and `arcturus_dpm_table`.
- Exported function: `arcturus_set_ppt_funcs(struct smu_context *smu)`.

## Control Flow
The header itself has no executable flow. The implementation fills SMU context function pointers by calling `arcturus_set_ppt_funcs`, then uses the DPM table concepts represented here to manage frequency levels and PCIe states.

## Dependencies
- Requires `struct smu_context` from the including SMU headers.
- Mirrors concepts used by `arcturus_ppt.c`, although that implementation primarily uses common `smu_dpm_table` structures for runtime tables.

## Integration Points
- Included by `arcturus_ppt.c`.
- The exported setter is called by higher-level SMU device setup when the ASIC is identified as Arcturus.
- Pstate constants are used to populate UMD-facing standard/min/peak clock states.

## Risks
- `MAX_PCIE_CONF` is also defined in `smu_v11_0.h`; duplicate values must stay consistent.
- Local Arcturus DPM structs can diverge from common SMU DPM structures if both are maintained independently.
- UMD pstate indexes assume enough DPM levels are present and need fallback logic when tables are shorter.

## Test/Build Signals
- Compile signal is inclusion by `arcturus_ppt.c`.
- Link signal is successful resolution of `arcturus_set_ppt_funcs`.
