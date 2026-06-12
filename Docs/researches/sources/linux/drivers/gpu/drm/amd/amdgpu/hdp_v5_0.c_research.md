# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v5_0.c

## Purpose
This file implements HDP v5.0 host data path helpers for cache invalidation, SRAM power modes, medium-grain clock gating, clock-gating state reporting, and basic register initialization.

## Important APIs/Data Structures
The exported `hdp_v5_0_funcs` table supplies generic HDP flush, v5-specific invalidate, clock-gating update and query, and register init callbacks. Internal helpers split power work into `hdp_v5_0_update_mem_power_gating` and `hdp_v5_0_update_medium_grain_clock_gating`.

## Control Flow
Invalidate either writes `HDP_READ_CACHE_INVALIDATE` directly and reads it back, or emits the write through a command ring. Clock-gating update first adjusts HDP memory power controls if LS/DS/SD flags are present, forcing IPH and RC clocks on while changing mode. It clears all SRAM power modes, then enables at most one requested mode with LS preferred over DS and SD, and finally drops clock overrides. Medium-grain clock gating toggles soft override bits for IPH, RC, DBUS, DYN, XDP register, and HDP register clocks. Register init sets `FLUSH_INVALIDATE_CACHE` in `HDP_MISC_CNTL`.

## Dependencies
The file depends on AMDGPU core, `hdp_v5_0.h`, HDP 5.0 offset/mask headers, SOC15 accessors, KFD ioctl clock-gating constants, and common `amdgpu_hdp_generic_flush`. It relies on `adev->cg_flags` to decide which modes are legal.

## Integration Points
ASIC setup assigns `hdp_v5_0_funcs` to `adev->hdp.funcs`. Common HDP flushing, GMC hardware init, and power-management clock-gating state changes call through this table. Command rings can be used for invalidate when `ring->funcs->emit_wreg` exists.

## Risks
The HDP 5.0 hardware does not support dynamic power mode switching, so the disable-before-enable sequence is important. Enabling multiple SRAM modes or dropping clock overrides too early could cause unstable HDP memory behavior. The SD path has a special RC fallback comment, making flag priority changes risky.

## Test/Build Signals
Build should resolve HDP 5.0 register fields. Runtime signals include successful HDP invalidate by direct MMIO and ring paths, `HDP_MISC_CNTL` flush/invalidate bit set after init, and clock-gating state reflecting MGCG plus exactly one LS/DS/SD memory mode according to `adev->cg_flags`.
