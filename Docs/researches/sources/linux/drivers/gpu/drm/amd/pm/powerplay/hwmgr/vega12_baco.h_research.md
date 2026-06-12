# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.h

## Purpose

`vega12_baco.h` declares the Vega12 BACO state-control entry point and includes the shared SMU9 BACO definitions needed for `enum BACO_STATE`.

## Important APIs and Data Structures

The only public function is `vega12_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.

The header does not define new structures. It relies on `smu9_baco.h` for the BACO state enum and related shared BACO declarations.

## Control Flow

This header has no executable control flow. Its single function supports callers that request a transition into or out of BACO. The implementation handles current-state checks, register command tables, SMC messaging, exit delay, and cleanup.

## Dependencies

The header includes `smu9_baco.h`. Through that include, it depends on `struct pp_hwmgr` visibility and `enum BACO_STATE` being available to callers.

It is implemented by `vega12_baco.c`, which uses SOC15 command tables and Vega12 SMC messages.

## Integration Points

The function integrates Vega12-specific BACO sequencing with the shared SMU9 BACO state model. Callers can use the generic BACO state enum while delegating all Vega12 register sequencing to the implementation.

## Risks

The API exposes only a generic target state and returns an integer status, so callers receive no detail about whether a failure occurred in pre-entry register programming, SMC entry, entry wait, exit programming, or cleanup.

Because the header includes only the shared BACO header, any caller that lacks `pp_hwmgr` visibility through that path would fail to compile.

## Test and Build Signals

Build validation should catch missing `smu9_baco.h`, `enum BACO_STATE` drift, or prototype mismatch with `vega12_baco.c`.

Runtime validation belongs to the implementation: no-op state requests should succeed, BACO entry and exit should complete, and failure status should propagate when the command tables or SMC message fail.
