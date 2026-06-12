# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_replay.h

## Purpose
- Defines the DMUB Replay object and callback table used by DC Replay management.
- Declares object lifecycle APIs for allocation and destruction.

## Important APIs/Data Structures
- `struct dmub_replay` stores the DC context and a pointer to `struct dmub_replay_funcs`.
- `struct dmub_replay_funcs` declares callbacks for state, enablement, settings copy, power optimization, general command sending, coasting vtotal, residency, and combined power/coasting updates.
- Function signatures expose `enum replay_state`, `struct replay_context`, `enum replay_FW_Message_type`, `union dmub_replay_cmd_set`, and `enum pr_residency_mode`.
- `dmub_replay_create()` and `dmub_replay_destroy()` provide lifecycle management.

## Control Flow
- This header is declarative; the implementation installs the function table during object construction.
- Higher-level Replay code drives firmware behavior by invoking the callbacks through this table.

## Dependencies
- Includes `dc_types.h` and `dmub_cmd.h` for Replay states, context structures, command unions, and residency modes.
- Forward-declares `struct dc_link` and `struct dmub_replay_funcs`.

## Integration Points
- Bridges generic DC Replay policy to the DMUB command implementation in `dmub_replay.c`.
- Allows Replay callers to avoid direct dependency on command-ring and GPINT implementation details.

## Risks
- Callback semantics require callers to copy settings before enabling Replay; the type system does not enforce setup ordering.
- The object stores a raw DC context pointer and relies on caller-controlled lifetime.

## Test/Build Signals
- Compile success validates Replay callback signatures across callers.
- Runtime validation comes from successful object creation and callback execution through the installed function table.
