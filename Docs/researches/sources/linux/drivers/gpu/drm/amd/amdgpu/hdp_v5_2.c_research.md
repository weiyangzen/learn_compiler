# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v5_2.c

## Purpose
This file implements HDP v5.2.1 helper callbacks, primarily for HDP flush/invalidate behavior and SRAM/clock-gating control on hardware with v5.2 register naming and ATOMIC memory fields.

## Important APIs/Data Structures
The exported `hdp_v5_2_funcs` table supplies `flush_hdp`, `update_clock_gating`, and `get_clock_gating_state`. Unlike v5.0, its `flush_hdp` callback is a local implementation rather than the generic helper. Internal helpers manage memory power gating and medium-grain clock gating.

## Control Flow
The local flush callback writes through the HDP flush register associated with the requested ring or device path. Power-gating update checks LS/DS/SD support, forces relevant clocks on through `HDP_CLK_CNTL`, disables all ATOMIC and RC memory power modes, enables one selected memory mode, sets the control-enable bits, and releases clock overrides. Medium-grain clock gating toggles soft override masks so hardware can gate or force HDP clocks. State query reads `HDP_CLK_CNTL` and `HDP_MEM_POWER_CTRL` to report MGCG and the active LS/DS/SD mode.

## Dependencies
The file depends on AMDGPU core, `hdp_v5_2.h`, HDP 5.2.1 register offset/mask headers, SOC15 MMIO helpers, and KFD ioctl clock-gating constants. Behavior is driven by `adev->cg_flags`.

## Integration Points
Generation setup assigns `hdp_v5_2_funcs` to the device HDP function table. GMC/device flush paths use its flush function, and power-management paths call update/query callbacks for HDP clock-gating state.

## Risks
The file is close to HDP v5.0 but uses different ATOMIC field names. Copying v5.0 IPH field logic here would program the wrong bits. As with v5.0, the disable-before-enable sequence prevents illegal dynamic power mode transitions. The absence of an `init_registers` callback means callers must tolerate a null init hook or initialize required HDP state elsewhere.

## Test/Build Signals
Build should validate HDP 5.2.1 field names and the exported function table. Runtime signals include successful HDP flushes, no invalid register accesses during clock-gating changes, and reported clock-gating flags matching the programmed ATOMIC memory mode.
