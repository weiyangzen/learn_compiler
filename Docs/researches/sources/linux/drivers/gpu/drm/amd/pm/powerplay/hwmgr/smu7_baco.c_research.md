# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.c

## Purpose
`smu7_baco.c` provides SMU7-generation BACO/BAMACO support detection, current-state query, and ASIC-specific state transition dispatch.

## Important APIs/data structures
- `smu7_get_bamaco_support()` returns `BACO_SUPPORT` when platform caps and BIF fuse strap indicate support.
- `smu7_baco_get_state()` reads `mmBACO_CNTL` and reports `BACO_STATE_IN` or `BACO_STATE_OUT`.
- `smu7_baco_set_state()` dispatches to Tonga, Fiji, Polaris, or CI-specific BACO implementations by `adev->asic_type`.
- `enum BACO_STATE` and `BACO_SUPPORT` come from the common BACO interface.

## Control flow
Support detection first checks `PHM_PlatformCaps_BACO`, then reads `mmCC_BIF_BX_FUSESTRAP0` for PX capability. State query reads `mmBACO_CNTL` and checks `BACO_MODE`. State setting is a switch over ASIC type, returning `-EINVAL` for unsupported chips.

## Dependencies
The file depends on amdgpu device access, register definitions from BIF and SMU7 headers, platform caps from `hwmgr`, and ASIC-specific helpers in `tonga_baco.h`, `fiji_baco.h`, `polaris_baco.h`, and optionally `ci_baco.h`.

## Integration points
SMU7 hardware-manager code can expose these helpers through BACO-capable power-management callbacks. The file is a dispatcher; actual transition sequences are implemented in ASIC-specific BACO modules.

## Risks
Support depends on both BIOS platform caps and hardware fuse state; either being wrong changes feature exposure. Register reads assume the relevant block is accessible in the current power state. Unsupported ASICs fail with `-EINVAL`, so callers must handle absence cleanly.

## Test/build signals
Build signals include availability of ASIC-specific BACO helpers and conditional CI support. Runtime tests should cover supported and unsupported ASIC types, platform-cap disabled cases, fuse disabled cases, and state query after entering/exiting BACO.
