# Research: sources/linux/arch/alpha/include/asm/err_ev7.h

## Purpose
This header defines EV7 PAL logout and environmental subpacket layouts, plus a small helper for organizing EV7 machine-check/error-log data.

## Important APIs/data structures
- Subpacket structs for logout, processor, zbox, rbox, I/O, and environmental telemetry: `ev7_pal_logout_subpacket`, `ev7_pal_processor_subpacket`, `ev7_pal_zbox_subpacket`, `ev7_pal_rbox_subpacket`, `ev7_pal_io_subpacket`, `ev7_pal_environmental_subpacket`.
- `ev7_lf_env_index(type)`: converts PAL environmental type codes into a dense `0..6` index, guarded by `BUG_ON`.
- `struct ev7_pal_subpacket`: union wrapper over all PAL subpacket types.
- `struct ev7_lf_subpackets`: collector structure holding pointers to parsed subpackets and the associated I/O port ID.

## Control flow
The only executable logic is `ev7_lf_env_index()`, which validates that `type` is between the ambient-temperature and hot-plug PAL environmental type constants, then subtracts the base value to produce an array index. The rest of the header provides exact logout-frame layouts for parsers.

## Dependencies
- `union el_timestamp` and PAL error type constants from `err_common.h`.
- `BUG_ON()` support from the architecture bug infrastructure.

## Integration points
- Used by EV7/Marvel/Wildfire-era machine-check parsers to decode PAL-provided subpackets.
- `ev7_lf_subpackets` supports a parser architecture that first indexes packets, then hands structured pointers to higher-level handlers.

## Risks
- The structures must match PAL firmware logout formats exactly.
- `BUG_ON()` in the index helper means invalid environmental types are treated as kernel-fatal programmer errors, not recoverable parse issues.

## Test/build signals
- Build validation is by successful parser compilation.
- Runtime signals include correct decoding of EV7 logout frames and environmental events.
