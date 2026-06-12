# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.h

## Purpose

`tonga_baco.h` is the public BACO interface header for the Tonga powerplay hardware manager path. It does not implement any behavior directly; it exposes the Tonga-specific state transition entry point so a hardware-manager function table or related power-management code can request entry to, or exit from, BACO.

In this subset, it is useful as the SMU7-era counterpart to the Vega10 BACO header. Both headers follow the same pattern: include the generation-specific BACO helper header and declare an ASIC-specific `*_baco_set_state()` function taking `struct pp_hwmgr *` and `enum BACO_STATE`.

## Important APIs/Data Structures

- `tonga_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` is the only API declared here. The caller supplies the powerplay hardware-manager object and target BACO state.
- `struct pp_hwmgr` is not defined in this header; it is made visible through the included `smu7_baco.h` dependency chain.
- `enum BACO_STATE` is also supplied by the included SMU7 BACO support header and represents the target BACO state, typically in or out of the low-power mode.

## Control Flow

This file has no runtime control flow. Compile-time flow is limited to the include guard and the dependency on `smu7_baco.h`. Any code including this header can call `tonga_baco_set_state()` once the implementation is linked.

## Dependencies

- `smu7_baco.h` supplies the shared SMU7 BACO declarations needed by the prototype.
- The declared function depends on external implementation and on the common powerplay hardware-manager type.

## Integration Points

- Integrates Tonga-specific BACO control into the wider AMD powerplay hardware-manager interface.
- Mirrors the Vega10 header shape, making BACO state operations pluggable by ASIC generation through per-ASIC function tables.
- The signature aligns with `vega10_baco_set_state()` in this work item, supporting a common caller model around `struct pp_hwmgr` and `enum BACO_STATE`.

## Risks

- This header exposes only a prototype, so type and ABI drift in `smu7_baco.h`, `struct pp_hwmgr`, or `enum BACO_STATE` would break consumers at build time.
- Because the implementation is elsewhere, readers must not infer Tonga transition sequencing from this file.
- There are no local guards around invalid state values; callers and the implementation must validate transitions.

## Test/Build Signals

- Build signal: successful compilation of consumers confirms that `smu7_baco.h` provides `struct pp_hwmgr` and `enum BACO_STATE` declarations compatible with this prototype.
- Link signal: any build using this declaration must provide a matching `tonga_baco_set_state()` definition.
- Runtime signal is outside this file; BACO entry/exit behavior must be validated through the implementation and hardware-manager integration.
