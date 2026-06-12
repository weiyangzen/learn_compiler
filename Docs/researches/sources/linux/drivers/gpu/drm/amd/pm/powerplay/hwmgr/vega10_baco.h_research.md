# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.h

## Purpose

`vega10_baco.h` exposes the Vega10-specific BACO state transition function to the rest of the AMD powerplay hardware-manager code. It is a narrow interface header: consumers include it when they need to request a Vega10 ASIC transition into or out of BACO.

Within this group, `vega10_hwmgr.c` includes this header and installs `vega10_baco_set_state` into the `pp_hwmgr_func` table as `.set_asic_baco_state`.

## Important APIs/Data Structures

- `vega10_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` is the exported API declared by the header.
- `struct pp_hwmgr` is the powerplay hardware-manager context passed through to register-programming and SMC helper layers.
- `enum BACO_STATE` comes from `smu9_baco.h` and identifies whether the caller wants BACO entered or exited.

## Control Flow

The header itself has no runtime flow. It has a normal include guard, includes `smu9_baco.h`, and declares the Vega10 state setter. Runtime control flow is in `vega10_baco.c`.

## Dependencies

- `smu9_baco.h` provides SMU9 BACO state definitions and helper declarations used by the implementation and by callers.
- The corresponding implementation in `vega10_baco.c` depends on SOC15 register descriptors, SMU messaging, and Vega10 register masks.

## Integration Points

- `vega10_hwmgr.c` includes this file and maps:
  - `.get_asic_baco_state = smu9_baco_get_state`
  - `.set_asic_baco_state = vega10_baco_set_state`
- `vega10_hwmgr_init()` may call `vega10_baco_set_cap()` for passthrough devices, while the state setter declared here handles actual state transitions.
- The API matches the common powerplay BACO model: ASIC-specific implementation behind a common `struct pp_hwmgr` plus `enum BACO_STATE` signature.

## Risks

- The header assumes `smu9_baco.h` owns the correct SMU9 BACO contract; mismatched enum values would affect all callers.
- It does not express transition preconditions, such as whether DPM has been stopped or whether the ASIC is in a safe display state. Those constraints are enforced by higher-level sequencing and the `.c` implementation.
- Since the function is externally visible, signature changes require coordinated updates to the function table and any direct callers.

## Test/Build Signals

- Build signal: `vega10_hwmgr.c` and `vega10_baco.c` compile only if `smu9_baco.h` supplies compatible BACO declarations.
- Link signal: a matching `vega10_baco_set_state()` definition must be present.
- Runtime signal: BACO get/set hooks should report stable state transitions through the hardware-manager BACO callbacks, especially in passthrough or BACO-capable configurations.
