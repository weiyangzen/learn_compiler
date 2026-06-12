# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu12/smu_v12_0.c

## Purpose
`smu_v12_0.c` is the common helper layer for SMU12-based ASICs, currently centered on Renoir. It provides firmware status checks, SDMA and GFX power-gating helpers, GFXOFF control and status, SMU table teardown/default table loading, mode2 reset, soft frequency-limit programming, driver table address setup, VBIOS boot value extraction, and SMC message control initialization.

## Important APIs/Data Structures
- `smu_v12_0_check_fw_status` checks MP1 firmware interrupt enablement through PCIE register reads.
- Power helpers include `smu_v12_0_powergate_sdma`, `smu_v12_0_set_gfx_cgpg`, `smu_v12_0_gfx_off_control`, and `smu_v12_0_get_gfxoff_status`.
- Table helpers include `smu_v12_0_fini_smc_tables`, `smu_v12_0_set_default_dpm_tables`, and `smu_v12_0_set_driver_table_location`.
- `smu_v12_0_set_soft_freq_limited_range` maps generic SMU clock types to Renoir-era SMC messages such as `SetHardMinGfxClk`, `SetSoftMaxFclkByFreq`, and `SetSoftMaxVcn`.
- `smu_v12_0_get_vbios_bootup_values` fills `smu_table.boot_values` from AtomBIOS firmware and SMU clock info.

## Control Flow
ASIC-specific PPT code installs these helpers into `pptable_funcs` where common behavior is sufficient. GFXOFF disable sends `DisallowGfxOff` then polls the SMUIO GFXOFF status register until the GPU is back on or a 500 ms timeout expires. Soft clock limit requests first check whether DPM is enabled for the clock type, then send the matching hard-min and soft-max firmware messages. Boot value extraction reads Atom firmware info by content revision and supplements it with clock-info command table reads.

## Dependencies
The file depends on AMDGPU SMU context definitions, AtomBIOS/atomfirmware helpers, common SMU message helpers, SOC15 register macros, and SMU12 MP1/SMUIO register definitions. It assumes an APU-oriented environment for several helpers and uses `smu->is_apu`, `adev->pg_flags`, and `adev->in_s0ix` to guard power-gating behavior.

## Integration Points
`renoir_ppt.c` uses this file for firmware status, SDMA power gating, GFX CGPG, GFXOFF control/status, table cleanup, default DPM table loading, mode2 reset, soft frequency limits, driver table address setup, VBIOS boot values, and message-control initialization. Higher-level SMU common code uses the initialized message control to serialize SMC message traffic.

## Risks
- `smu_v12_0_set_soft_freq_limited_range` does not use the `automatic` parameter, so callers expecting automatic min/max reset semantics must handle that elsewhere.
- GFXOFF disable polling logs timeout but returns the original message result, which may hide a status-poll failure from callers.
- Table finalization only frees the SMU12-specific local tables and GPU metrics cache; callers must not assume it handles unrelated allocations.
- Boot value extraction assumes Atom firmware format revision 3 and returns `-EINVAL` otherwise.

## Test/Build Signals
Build success of SMU12 objects is the first signal. Runtime signals include `smu_v12_0_check_fw_status` returning 0, successful GFXOFF enable/disable with status changes, valid VBIOS boot clocks, successful DPM clocks table update from firmware, accepted soft clock limit SMC messages, and clean table teardown.
