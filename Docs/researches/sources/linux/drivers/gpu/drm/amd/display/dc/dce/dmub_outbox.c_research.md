# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_outbox.c

## Purpose
- Implements the command that enables DMUB outbox1 notifications toward the host CPU.
- Provides a single helper for configuring firmware-to-driver notification delivery.

## Important APIs/Data Structures
- `dmub_enable_outbox_notification()` builds a `DMUB_CMD__OUTBOX1_ENABLE` command in `union dmub_rb_cmd`.
- The command uses the `outbox1_enable` payload and sets `enable = true`.
- Payload size is computed from the command struct minus the command header.

## Control Flow
- The function zeroes the command, fills type/subtype/payload bytes, enables the notification flag, and sends it synchronously with `dc_wake_and_execute_dmub_cmd()`.
- No local state is retained; firmware maintains the enabled notification behavior.

## Dependencies
- Includes `dc.h`, `dc_dmub_srv.h`, `dmub_outbox.h`, and `dmub/inc/dmub_cmd.h`.
- Depends on a valid `struct dc_dmub_srv` with a context usable by `dc_wake_and_execute_dmub_cmd()`.

## Integration Points
- Called by DMUB service initialization or notification setup paths that need firmware outbox interrupts/messages enabled.
- Connects driver command-ring execution to firmware outbox delivery.

## Risks
- No null checks are performed for `dmub_srv` or its context; callers must only invoke this after DMUB service initialization.
- If firmware rejects or times out the command, this helper has no return value to report failure.

## Test/Build Signals
- Build success confirms the outbox command layout is still present in DMUB headers.
- Runtime signals include host receipt of DMUB outbox notifications after this command executes and absence of DMUB command timeout logs.
