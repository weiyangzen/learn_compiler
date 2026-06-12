# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v4_0.c

## Purpose
This file implements HDP v4 helper functions for host data path cache control, clock/power gating, register initialization, and HDP RAS error accounting. It provides the `amdgpu_hdp_funcs` table used by SOC15-era GMC and device code.

## Important APIs/Data Structures
The exported `hdp_v4_0_funcs` table supplies `flush_hdp`, `invalidate_hdp`, `update_clock_gating`, `get_clock_gating_state`, and `init_registers`. The file also exports `hdp_v4_0_ras`, backed by `hdp_v4_0_ras_hw_ops`, with query/reset hooks for HDP SRAM error counters. Internal helpers operate on `struct amdgpu_device`, optional `struct amdgpu_ring`, and `struct ras_err_data`.

## Control Flow
HDP invalidation skips newer HDP 4.4.x variants where the cache invalidate path is not used, otherwise it either writes `HDP_READ_CACHE_INVALIDATE` directly or emits a write on a ring. RAS query zeroes the caller's counts and, when HDP RAS is supported, adds the uncorrectable count from `HDP_EDC_CNT`; reset either writes zero on newer HDP or reads the counter on older hardware to clear it. Clock-gating updates choose between legacy `HDP_MEM_POWER_LS` and Vega20-style `HDP_MEM_POWER_CTRL` programming based on HDP IP version. Register init handles a 4.2.1 MMHUB control bit, skips most programming for SR-IOV VFs, enables flush/invalidate behavior, applies a 4.4.0 watermark, and programs nonsurface VRAM base registers.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_ras.h`, `hdp_v4_0.h`, HDP 4.0 register offset/mask headers, and KFD ioctl constants for clock-gating flag names. It uses SOC15 MMIO accessors, AMDGPU IP version checks, SR-IOV detection, and common `amdgpu_hdp_generic_flush`.

## Integration Points
`hdp_v4_0_funcs` is assigned to `adev->hdp.funcs` by generation setup code and is called by GMC hardware init, HDP flush helpers, and power-management clock-gating paths. `hdp_v4_0_ras` is attached by GMC v9 setup as the HDP RAS provider, letting common RAS code query and reset HDP counters.

## Risks
Version-specific register selection is the main risk: using `HDP_MEM_POWER_LS` where `HDP_MEM_POWER_CTRL` is required, or invalidating cache on excluded HDP 4.4.x variants, can produce incorrect hardware behavior. RAS reset semantics differ by version, so a write-versus-read mistake may fail to clear counters. `init_registers` depends on `adev->gmc.vram_start` being initialized before it programs nonsurface base registers.

## Test/Build Signals
Build should resolve HDP 4.0 register names and RAS structures. Runtime signals include successful HDP init during GMC hardware init, HDP flush/invalidate completing without MMIO faults, clock-gating flags reflecting `AMD_CG_SUPPORT_HDP_LS` or default MGCG on 4.4.x, and RAS queries showing HDP uncorrectable counts only when supported.
