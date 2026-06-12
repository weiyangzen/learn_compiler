# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v6_0.c

## Purpose
This file implements HDP v6 callbacks for memory power gating and clock-gating state reporting. It is a compact function-table implementation for newer HDP hardware that relies on generic HDP flushing and does not define invalidate or register-init callbacks.

## Important APIs/Data Structures
The exported `hdp_v6_0_funcs` table provides `flush_hdp`, `update_clock_gating`, and `get_clock_gating_state`. Internal logic uses a special `regHDP_CLK_CNTL_V6_1` definition for HDP IP version 6.1.0 and standard `regHDP_CLK_CNTL` otherwise.

## Control Flow
`hdp_v6_0_update_clock_gating` exits if no LS/DS/SD support flags are set. It reads the correct clock-control register, forces RC memory clocks on, clears all ATOMIC and RC memory LS/DS/SD modes, then enables one mode when requested. For v6 the priority is SD, then LS, then DS, and both ATOMIC and RC sides are programmed. Control-enable bits are set before releasing the RC clock override. `hdp_v6_0_get_clockgating_state` reads `HDP_MEM_POWER_CTRL` and reports the active ATOMIC LS/DS/SD mode.

## Dependencies
The file depends on AMDGPU core, `hdp_v6_0.h`, HDP 6.0 register offset/mask headers, SOC15 MMIO helpers, and KFD ioctl clock-gating constants. It relies on `adev->cg_flags` and `amdgpu_ip_version` for mode and register selection.

## Integration Points
Generation setup assigns `hdp_v6_0_funcs` to `adev->hdp.funcs`. Common HDP flush paths call `amdgpu_hdp_generic_flush`, while power-management paths use the v6 update/query callbacks.

## Risks
The register alias for HDP 6.1.0 is a notable compatibility risk: using the normal clock-control offset on that version would program the wrong register. The SD-first mode priority differs from v5.0's LS preference, so refactors across HDP generations must preserve intended behavior. The function table lacks invalidate/init callbacks, requiring callers to check for optional hooks.

## Test/Build Signals
Build should resolve HDP 6.0 field names and the local v6.1 clock-control constant. Runtime signals include successful generic flushes, no MMIO timeout or invalid register warnings during clock-gating transitions, and state reporting that matches ATOMIC memory power fields.
