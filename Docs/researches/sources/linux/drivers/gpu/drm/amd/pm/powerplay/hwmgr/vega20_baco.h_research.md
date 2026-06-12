# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.h

## Purpose
`vega20_baco.h` declares the Vega20 BACO/BAMACO helper interface used by PowerPlay hardware-manager code and pulls in the common BACO state and command definitions.

## Important APIs/data structures
- `vega20_get_bamaco_support()` reports whether the platform and hardware straps indicate BACO/BAMACO support.
- `vega20_baco_get_state()` returns the current `enum BACO_STATE`.
- `vega20_baco_set_state()` requests transition to `BACO_STATE_IN` or `BACO_STATE_OUT`.
- `vega20_baco_apply_vdci_flush_workaround()` performs the Vega20 VDCI flush workaround through SMU messaging.
- `enum BACO_STATE` and support constants come from `common_baco.h`.

## Control flow
- The header has no runtime control flow.
- Consumers include this header to wire the function declarations into Vega20 power-management operations; the implementation handles register reads, SMU messages, and cleanup sequencing.

## Dependencies
- Includes `hwmgr.h` for `struct pp_hwmgr`.
- Includes `common_baco.h` for BACO states and shared BACO definitions.
- The declarations depend on the implementation in `vega20_baco.c`.

## Integration points
- Expected consumers are Vega20 hwmgr or BACO orchestration code that needs support checks, state queries, state transitions, or the VDCI workaround.
- The interface is intentionally small and mirrors the common BACO operations used by other ASIC-specific BACO files.

## Risks
- The header exposes `vega20_get_bamaco_support()` with the same spelling as the implementation; any caller expecting `baco` naming may miss this API.
- No typed wrapper constrains legal target states beyond `enum BACO_STATE`; invalid enum values are possible in C callers.
- Signature changes must remain synchronized with any hwmgr function-table assignments in Vega20 code.

## Test/build signals
- Compilation validates declaration/definition consistency and availability of `struct pp_hwmgr` and `enum BACO_STATE`.
- Runtime validation is through support checks, BACO state transitions, and successful VDCI workaround execution by callers.
