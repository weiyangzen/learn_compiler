# Research: sources/linux/drivers/gpu/drm/imagination/pvr_dump.c

## Purpose
This file decodes and logs firmware context-reset notifications for the PowerVR driver.

## Important APIs/data structures
`get_reset_reason_desc()` maps `enum rogue_context_reset_reason` values to readable strings. `get_dm_name()` maps firmware data-master IDs to readable names. `pvr_dump_context_reset_notification()` prints context scope, reset reason, data master, job reference, and optional page-fault address from `rogue_fwif_fwccb_cmd_context_reset_data`.

## Control flow
FWCCB processing calls the dump function when a context reset notification is received. The function formats the notification through DRM info logs and conditionally includes all-context and page-fault details based on flags.

## Dependencies
It depends on `pvr_device.h`, `pvr_dump.h`, PowerVR firmware interface definitions, DRM logging, and Linux types.

## Integration points
`pvr_ccb.c` dispatches `ROGUE_FWIF_FWCCB_CMD_CONTEXT_RESET_NOTIFICATION` into this module.

## Risks
Unknown reset reasons or data masters are logged as `Unknown`, which preserves robustness but may hide new firmware values until mappings are updated.

## Test/build signals
Runtime signal is clear diagnostic logging when firmware reports context resets, including page-fault addresses when present.
