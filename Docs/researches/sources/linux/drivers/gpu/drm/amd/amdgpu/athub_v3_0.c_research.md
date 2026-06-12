# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v3_0.c

## Purpose
`athub_v3_0.c` implements ATHUB v3 clock-gating and light-sleep control, including register-address differences for v3.0.1 and v3.3.0.

## Important APIs/Data Structures
- Public APIs: `athub_v3_0_set_clockgating()` and `athub_v3_0_get_clockgating()`.
- `athub_v3_0_get_cg_cntl()` and `athub_v3_0_set_cg_cntl()` abstract the correct ATHUB misc-control register per IP version.
- Static defines supply alternate register offsets for v3.0.1 and v3.3.0.

## Control Flow
The getter/setter helpers choose the register address based on `amdgpu_ip_version()`. `set_clockgating()` skips SR-IOV VFs, then supports IP versions 3.0.0, 3.0.1, 3.0.2, and 3.3.0. The update helpers toggle CG and LS bits according to the requested state and `adev->cg_flags`. `get_clockgating()` reads the selected control register and reports active ATHUB MGCG/LS bits.

## Dependencies
It depends on AMDGPU core, `athub_v3_0.h`, generated ATHUB 3.0 register headers, `navi10_enum.h`, and SOC15 common helpers.

## Integration Points
AMDGPU power-management code uses this for ATHUB v3 variants, while the local register-selection helpers hide revision-specific address differences from common clock-gating logic.

## Risks
- Incorrect IP-version matching can read or write the wrong misc-control offset.
- For unsupported versions the register helpers fall back to the generic register but the setter only calls them for the explicit allowlist.
- Capability flags determine whether bits are set or cleared, so bad `cg_flags` propagate directly to hardware state.

## Test/Build Signals
Build signals include generated ATHUB 3.0 macro availability. Runtime signals include correct register selection on v3.0.1/v3.3.0 and expected MGCG/LS flag reporting after state transitions.
