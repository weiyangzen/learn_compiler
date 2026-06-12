# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v4_1_0.c

## Purpose
`athub_v4_1_0.c` implements ATHUB v4.1.0 clock-gating and light-sleep control.

## Important APIs/Data Structures
- Public APIs: `athub_v4_1_0_set_clockgating()` and `athub_v4_1_0_get_clockgating()`.
- Static helpers read/write ATHUB misc-control state only for IP version 4.1.0.
- It uses `ATHUB_MISC_CNTL__CG_ENABLE_MASK` and `ATHUB_MISC_CNTL__CG_MEM_LS_ENABLE_MASK`.

## Control Flow
`athub_v4_1_0_get_cg_cntl()` returns the misc-control register for IP version 4.1.0 and `0` for other versions. `set_clockgating()` skips SR-IOV VFs, then toggles MGCG and LS for 4.1.0 only. The update helpers compare old and new register values before writing. `get_clockgating()` reads through the versioned helper and reports active flags.

## Dependencies
It depends on AMDGPU core, `athub_v4_1_0.h`, generated ATHUB 4.1.0 offset/mask headers, and SOC15 common helpers.

## Integration Points
This file is wired into AMDGPU power-management callbacks for hardware exposing ATHUB IP version 4.1.0.

## Risks
- `get_clockgating()` on unsupported IP versions reads as zero from the helper and reports no flags, which can hide miswiring.
- Setter no-ops for unsupported versions without error.
- Register writes are capability-gated by `adev->cg_flags`, so bad capability setup directly affects hardware power state.

## Test/Build Signals
Build signals include ATHUB 4.1.0 register macro availability. Runtime signals include correct MGCG/LS bit updates on IP 4.1.0 and no register writes on SR-IOV VF.
