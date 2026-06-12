# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v2_1.c

## Purpose
`athub_v2_1.c` controls ATHUB v2.1-family medium-grain clock gating and light sleep.

## Important APIs/Data Structures
- Public APIs: `athub_v2_1_set_clockgating()` and `athub_v2_1_get_clockgating()`.
- Helpers operate on `mmATHUB_MISC_CNTL` using ATHUB 2.1 generated bit masks.
- Supported IP versions include 2.1.0, 2.1.1, 2.1.2, and 2.4.0.

## Control Flow
`set_clockgating()` skips SR-IOV VFs, checks the ATHUB IP version, and toggles the CG and LS bits when the requested state is `AMD_CG_STATE_GATE`. Each helper reads the current register, applies capability checks from `adev->cg_flags`, clears the bit when disabled or unsupported, and writes only on change. `get_clockgating()` reports active bits from the same control register.

## Dependencies
It depends on AMDGPU core, `athub_v2_1.h`, generated ATHUB 2.1 offset/mask headers, and SOC15 common register helpers.

## Integration Points
AMDGPU power-management paths call this for ATHUB v2.1/v2.4 hardware to apply global clock-gating state and collect feature flags.

## Risks
- Unsupported IP versions are silently ignored in the setter.
- Setter clears bits when capability flags are absent; capability configuration errors can disable hardware features.
- `get_clockgating()` does not special-case SR-IOV VF, so reads must be valid in the caller context.

## Test/Build Signals
Build signals include valid ATHUB 2.1 register macros. Runtime signals include correct MGCG/LS bit state after clock-gating transitions and flag reporting in diagnostics.
