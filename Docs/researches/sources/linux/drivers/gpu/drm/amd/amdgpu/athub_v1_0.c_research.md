# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v1_0.c

## Purpose
`athub_v1_0.c` controls ATHUB v1 clock gating and light sleep for supported SOC15-era IP versions.

## Important APIs/Data Structures
- Public APIs: `athub_v1_0_set_clockgating()` and `athub_v1_0_get_clockgating()`.
- Static helpers update medium-grain clock gating and medium-grain memory light sleep.
- It reads and writes `mmATHUB_MISC_CNTL` using `RREG32_SOC15()` and `WREG32_SOC15()`.
- Relevant bits are `ATHUB_MISC_CNTL__CG_ENABLE_MASK` and `ATHUB_MISC_CNTL__CG_MEM_LS_ENABLE_MASK`.

## Control Flow
`set_clockgating()` exits early for SR-IOV VFs, switches on ATHUB IP version, and for supported versions toggles MGCG and light-sleep bits according to `AMD_CG_STATE_GATE`. Each helper reads the current register, applies `adev->cg_flags` capability gates, and writes only when the value changes. `get_clockgating()` reads the same register and ORs active ATHUB MGCG/LS flags into the caller-provided flag mask.

## Dependencies
It depends on `amdgpu.h`, `athub_v1_0.h`, generated ATHUB v1 offset/mask headers, `vega10_enum.h`, and `soc15_common.h`.

## Integration Points
AMDGPU power-management and IP-block clock-gating callbacks call these functions for ATHUB IP versions 9.0.0 through 9.4.0 and 1.5.0.

## Risks
- `get_clockgating()` sets `*flags = 0` for SR-IOV VF but continues to read the register, unlike `set_clockgating()` which returns early.
- Light sleep requires both MC_LS and HDP_LS flags, so missing capability flags prevent enabling ATHUB LS even if hardware supports it.
- Unsupported IP versions silently do nothing in `set_clockgating()`.

## Test/Build Signals
Build signals include generated register macros resolving. Runtime signals include correct ATHUB MGCG/LS bits toggling when global clock-gating state changes and reported flags matching the register state.
