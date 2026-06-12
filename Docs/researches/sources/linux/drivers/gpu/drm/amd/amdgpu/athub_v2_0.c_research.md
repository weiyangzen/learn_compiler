# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v2_0.c

## Purpose
`athub_v2_0.c` implements ATHUB v2.0 clock-gating and light-sleep control for selected IP versions.

## Important APIs/Data Structures
- Public APIs: `athub_v2_0_set_clockgating()` and `athub_v2_0_get_clockgating()`.
- Static helpers update `mmATHUB_MISC_CNTL` for medium-grain clock gating and memory light sleep.
- It uses generated ATHUB 2.0 offset, mask, and default headers.

## Control Flow
`set_clockgating()` returns immediately for SR-IOV VFs, then enables/disables MGCG and LS only for IP versions 1.3.1, 2.0.0, and 2.0.2. The helper functions first check capability flags and return without touching the register if unsupported. `get_clockgating()` reads the ATHUB control register and reflects active bits into `AMD_CG_SUPPORT_ATHUB_MGCG` and `AMD_CG_SUPPORT_ATHUB_LS`.

## Dependencies
It depends on AMDGPU core, `athub_v2_0.h`, generated ATHUB 2.0 register headers, and SOC15 register access helpers.

## Integration Points
The file is used by AMDGPU IP-block power-management code for ATHUB v2.0-family hardware when reporting and applying clock-gating state.

## Risks
- Unsupported IP versions are ignored without error.
- Capability checks in setters mean `get_clockgating()` can report a bit that was set by firmware or earlier code even when the current `cg_flags` would not enable it.
- Register semantics depend on generated ATHUB 2.0 masks matching the hardware version.

## Test/Build Signals
Build signals include successful resolution of ATHUB 2.0 register macros. Runtime signals include no-op behavior on SR-IOV VF, correct bit toggling on supported IP versions, and clock-gating flags matching `mmATHUB_MISC_CNTL`.
