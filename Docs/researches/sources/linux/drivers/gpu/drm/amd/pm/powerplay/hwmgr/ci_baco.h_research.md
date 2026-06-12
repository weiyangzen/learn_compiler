# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.h

## Purpose

`ci_baco.h` declares the CI BACO state-transition entry point for the SMU7 hardware-manager layer.

## Important APIs/data structures

- `ci_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` requests entry to or exit from BACO on CI hardware.
- The header includes `smu7_baco.h`, which supplies `struct pp_hwmgr` context and `enum BACO_STATE`.

## Control flow

The header has no executable flow. It provides the prototype used by chip backend initialization or callback tables that need to call the CI-specific implementation in `ci_baco.c`.

## Dependencies

It depends on `smu7_baco.h` for the BACO state enum and hardware-manager declarations. Include guards prevent duplicate declarations.

## Integration points

The SMU7/CI backend includes this header when wiring BACO support into `hwmgr_func->set_asic_baco_state` or equivalent chip-specific control paths.

## Risks

The declaration must remain synchronized with the implementation. Because the header exposes only the set-state API, callers must obtain state and capability through the shared SMU7 BACO interfaces rather than assuming CI-specific table details.

## Test/build signals

Compilation of CI BACO and any backend that references `ci_baco_set_state()` is the primary signal. Link success confirms the implementation object is present in the hwmgr Makefile.
