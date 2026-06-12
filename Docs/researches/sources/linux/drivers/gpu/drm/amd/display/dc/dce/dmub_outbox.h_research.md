# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_outbox.h

## Purpose
- Declares the helper for enabling DMUB outbox notifications.
- Keeps the outbox setup interface minimal for callers that only need to enable firmware-to-host messages.

## Important APIs/Data Structures
- Forward-declares `struct dc_dmub_srv`.
- Declares `dmub_enable_outbox_notification(struct dc_dmub_srv *dmub_srv)`.

## Control Flow
- This header has no runtime execution.
- Callers pass the initialized DMUB service to the implementation, which sends the outbox enable command.

## Dependencies
- Avoids heavy includes by using a forward declaration.
- The implementation depends on DMUB command and DC service headers.

## Integration Points
- Included by DMUB setup or notification code that enables outbox1 events.
- Provides the local C interface to the DMUB outbox enable command.

## Risks
- The API has no return status, so callers cannot distinguish success from command timeout through the function signature.
- Because only the service pointer is typed here, lifecycle correctness is enforced by callers and implementation assumptions.

## Test/Build Signals
- Compile success checks only the declaration and forward type use.
- Runtime validation is the successful arrival of DMUB outbox notifications after enabling.
