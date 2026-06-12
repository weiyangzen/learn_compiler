# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.h

## Purpose

`polaris_baco.h` declares the Polaris/VegaM BACO state-transition function for the SMU7 hardware-manager backend.

## Important APIs/data structures

- `polaris_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` requests a Polaris-family BACO state change.
- The included `smu7_baco.h` supplies shared BACO and hwmgr types.

## Control flow

The header contains only an include guard, dependency include, and function prototype. Control flow lives in `polaris_baco.c`.

## Dependencies

It depends on `smu7_baco.h` and the corresponding implementation object in the hwmgr build list.

## Integration points

Polaris-family backend code includes this header when binding chip-specific BACO support into generic PowerPlay callbacks.

## Risks

The header does not expose capability checks or current-state reads; callers must use shared BACO helpers for those operations. Prototype mismatch with the implementation would be caught at build time.

## Test/build signals

Compilation and link success for code referencing `polaris_baco_set_state()` are the primary signals. Hardware validation is covered through the implementation's BACO enter/exit tests.
