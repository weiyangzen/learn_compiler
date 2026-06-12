# Research: sources/linux/drivers/gpu/drm/imagination/pvr_dump.h

## Purpose
This header declares the PowerVR firmware dump/logging helper for context reset notifications.

## Important APIs/data structures
It forward-declares `struct pvr_device` and `struct rogue_fwif_fwccb_cmd_context_reset_data`, and declares `pvr_dump_context_reset_notification()`.

## Control flow
Firmware event processing includes this header and calls the declared function when a context reset notification command arrives.

## Dependencies
The header itself has no external includes beyond its guard and forward declarations.

## Integration points
It links FWCCB command processing with diagnostic reset logging.

## Risks
The API is logging-only; callers should not assume it handles recovery or state mutation.

## Test/build signals
Compilation validates the function contract. Runtime signal is diagnostic output during context reset notifications.
