# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.h

## Purpose
`smu7_baco.h` declares the SMU7 BACO/BAMACO helper interface.

## Important APIs/data structures
- `smu7_get_bamaco_support(struct pp_hwmgr *hwmgr)` reports support status.
- `smu7_baco_get_state(struct pp_hwmgr *hwmgr, enum BACO_STATE *state)` queries current BACO state.
- `smu7_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` requests a BACO transition.
- It includes `hwmgr.h` and `common_baco.h` for hardware-manager and BACO enum definitions.

## Control flow
The header has no executable logic. It exposes support-query, state-query, and transition calls implemented by `smu7_baco.c`.

## Dependencies
Consumers need SMU7 hardware-manager context and common BACO definitions. The implementation also depends on ASIC-specific BACO modules, but that detail is hidden by this header.

## Integration points
Power-management code can include this header to integrate SMU7 BACO handling into higher-level runtime power or suspend/resume flows.

## Risks
The state output pointer must be valid for `smu7_baco_get_state()`. Callers should not assume every SMU7-family ASIC can transition through the common setter.

## Test/build signals
Compile tests should ensure BACO enum definitions are visible. Runtime tests should call support, get-state, and set-state paths on representative supported and unsupported ASICs.
