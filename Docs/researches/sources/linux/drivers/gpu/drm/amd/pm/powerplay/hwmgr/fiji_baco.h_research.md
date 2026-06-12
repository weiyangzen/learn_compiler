# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.h

## Purpose

`fiji_baco.h` declares the Fiji BACO state-transition function for use by the VI/SMU7 hardware-manager backend.

## Important APIs/data structures

- `fiji_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` requests Fiji BACO entry or exit.
- Inclusion of `smu7_baco.h` supplies shared BACO state and hwmgr types.

## Control flow

The header has no executable control flow. It exposes the implementation in `fiji_baco.c` to backend code.

## Dependencies

It depends on `smu7_baco.h` and on the implementation object being built through the hwmgr Makefile.

## Integration points

Fiji backend initialization or callback tables include this header when binding Fiji-specific BACO programming to generic PowerPlay BACO APIs.

## Risks

Prototype drift between header and implementation would cause build failures. The header intentionally hides the command tables, so callers should treat the function as an atomic state transition and avoid duplicating parts of the sequence.

## Test/build signals

Compilation of Fiji BACO and link resolution for `fiji_baco_set_state()` confirm the declaration is integrated. Runtime validation is covered by the corresponding `.c` state-transition path.
