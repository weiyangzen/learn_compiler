# Research: sources/linux/drivers/block/drbd/drbd_state.h

## Purpose
`drbd_state.h` is the public state-management header for DRBD internals. It defines the compact macros used to express state transitions, the flag set controlling how transitions are processed, the packed per-device state representation, and the function prototypes implemented primarily in `drbd_state.c`.

## Important APIs/Data Structures
- `NS`, `NS2`, `NS3`: construct `(mask, value)` pairs for state updates without reading current state first.
- `_NS`, `_NS2`, `_NS3`: read current device state and produce a concrete new state value for lock-held callers.
- `enum chg_state_flags`: behavior modifiers for requests, including hard-vs-soft validation, verbose logging, completion waiting, serialization, local-only updates, display masks, and metadata-I/O inhibition.
- `union drbd_dev_state`: packed bitfield view of role, peer role, connection state, disk states, and resync suspension bits for a single device perspective.
- Entry-point declarations: `drbd_change_state()`, `drbd_force_state()`, `_drbd_request_state()`, `_drbd_set_state()`, `conn_request_state()`, and helpers such as `print_st_err()`.
- Aggregation helpers: `conn_highest_role()`, `conn_highest_peer()`, `conn_highest_disk()`, `conn_lowest_disk()`, `conn_highest_pdsk()`, `conn_lowest_conn()`.

## Control Flow
- The header does not execute logic directly beyond inline macro expansion and the small `drbd_request_state()` wrapper.
- Callers typically build a transition with `NS(...)` and pass it to `drbd_request_state()`, which routes to `_drbd_request_state()` with `CS_VERBOSE | CS_ORDERED`.
- Lock-held internal code can use `_NS*` macros to derive a full next state from current state before passing it to `_drbd_set_state()`.
- Display-control flags (`CS_DC_*`) let the implementation decide which portions of a transition should be printed in state-change logs.

## Dependencies
- Forward-declares `struct drbd_device` and `struct drbd_connection`.
- Assumes `union drbd_state`, role/disk/connection enums, and `drbd_read_state()` are defined in included DRBD internals elsewhere.
- Depends on Linux endian bitfield configuration for `union drbd_dev_state`.

## Integration Points
- This header is the shared contract between callers throughout DRBD and the implementation in `drbd_state.c`.
- `drbd_strings.h` is not included here, but the prototypes declared here are designed to work with the logging/string conversion routines used by the implementation.
- `drbd_worker.c` relies indirectly on these APIs because resync, detach, and connection worker paths trigger state transitions through the declared interfaces.

## Risks
- The macros are concise but easy to misuse because they rely on field-token concatenation and on the caller understanding whether a mask/value pair or a fully materialized state is required.
- `union drbd_dev_state` is explicitly endian-sensitive; unsupported bitfield layout triggers a compile-time error, and subtle layout assumptions matter for any code casting from `union drbd_state`.
- `enum chg_state_flags` packs both execution semantics and logging-display controls into one flag set, which increases the chance of accidental coupling.

## Test/Build Signals
- The header contains a compile-time guard for unsupported endianness.
- Successful compilation across DRBD callers is the main signal that the macro contracts and function prototypes remain consistent.
- Runtime validation is delegated to the implementation in `drbd_state.c`; this header’s primary signal surface is whether callers build the intended masks, values, and flags.
