# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v7_0.c

## Purpose
This file implements HDP v7 clock and memory power-gating callbacks. Like v6, it provides a small `amdgpu_hdp_funcs` table using the generic HDP flush path plus generation-specific power-mode programming.

## Important APIs/Data Structures
The exported `hdp_v7_0_funcs` table provides `flush_hdp`, `update_clock_gating`, and `get_clock_gating_state`. Internal code programs `regHDP_CLK_CNTL` and `regHDP_MEM_POWER_CTRL` using HDP v7 field definitions.

## Control Flow
The update callback exits if LS/DS/SD flags are absent. It reads clock and memory-power controls, forces memory clocks on while changing state, clears IPH and RC power-control modes, enables one requested mode when `enable` is true, sets memory power-control enable bits, and clears clock override bits afterward. The state query checks `HDP_MEM_POWER_CTRL` and reports the active HDP LS/DS/SD flag.

## Dependencies
Dependencies are AMDGPU core, `hdp_v7_0.h`, HDP 7.0 register offset/mask headers, SOC15 MMIO helpers, and KFD ioctl clock-gating constants. The code relies on `adev->cg_flags` for supported mode selection.

## Integration Points
ASIC setup binds `hdp_v7_0_funcs` into `adev->hdp.funcs`. Common HDP flush calls use `amdgpu_hdp_generic_flush`, while clock-gating control in power-management paths dispatches to the v7 update/query helpers.

## Risks
The HDP v7 code is short but register-field sensitive. Mode priority and clock override sequencing must match hardware requirements. As with v6, no invalidate or init callback is supplied, so callers must treat those hooks as optional.

## Test/Build Signals
Build should resolve HDP 7.0 register fields and the exported table. Runtime signals include successful HDP flushes and clock-gating state flags matching memory-power register settings after gate/ungate transitions.
