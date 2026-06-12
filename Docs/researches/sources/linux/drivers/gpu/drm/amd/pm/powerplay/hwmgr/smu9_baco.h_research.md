# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.h

## Purpose

This header exposes the SMU9 BACO support and state-query functions. It is the small interface layer between SMU9-specific register probing and common BACO state-management code.

## Important APIs/Data Structures

- `smu9_get_bamaco_support(struct pp_hwmgr *hwmgr)` reports whether the platform and hardware straps support BACO/BAMACO.
- `smu9_baco_get_state(struct pp_hwmgr *hwmgr, enum BACO_STATE *state)` reports whether the GPU is currently in or out of BACO mode.
- The header includes `hwmgr.h` for the hardware-manager type and `common_baco.h` for `enum BACO_STATE` and BACO support constants.

## Control Flow

- The header contains no executable flow. It declares two queries that callers use before or during BACO state transitions.
- A typical BACO path probes support first, then reads state to decide whether an enter or exit transition is necessary.

## Dependencies

- Depends directly on the PowerPlay hardware-manager definition and the common BACO contract.
- Implementations are provided by `smu9_baco.c`, which depends on SOC15 register access.

## Integration Points

- SMU9/Vega hardware-manager BACO code includes this header when wiring BACO support callbacks.
- Common BACO helpers can consume the enum state without knowing SMU9 register details.

## Risks

- The API only reports support or state; it does not perform state transitions. Callers must combine it with the correct SMU9 BACO enter/exit implementation elsewhere.
- There is no const annotation on `hwmgr`, so callers can pass mutable manager state even for pure queries.
- `smu9_baco_get_state` relies on callers providing a valid output pointer; the header contract does not document error behavior for null pointers.

## Test/Build Signals

- Build signal: including this header should resolve `struct pp_hwmgr` and `enum BACO_STATE`.
- Link signal: both declarations must resolve to `smu9_baco.c`.
- Runtime signal: query callers should see stable unsupported/support values and state changes that match actual BACO transitions.
