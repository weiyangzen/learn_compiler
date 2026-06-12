# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_scheduler_abi.h

## Purpose
This header defines GuC scheduler ABI constants for engine classes, client priorities, GuC IDs, context registration flags, and scheduler group metadata.

## Important APIs/data structures
- `GUC_RENDER_CLASS`, `GUC_VIDEO_CLASS`, `GUC_VIDEOENHANCE_CLASS`, `GUC_BLITTER_CLASS`, `GUC_COMPUTE_CLASS`, and `GUC_GSC_OTHER_CLASS` enumerate GuC engine classes.
- `GUC_MAX_ENGINE_CLASSES` and `GUC_MAX_INSTANCES_PER_CLASS` bound resource arrays.
- `GUC_CLIENT_PRIORITY_*` defines GuC scheduling priority levels.
- `GUC_ID_MAX` and `GUC_ID_UNKNOWN` bound GuC context identifiers.
- `CONTEXT_REGISTRATION_FLAG_*` and context type constants encode KMD and compression-save flags.
- `struct guc_sched_group` provides scheduling group ID, reserved dword, and execution mask.

## Control flow
There is no executable code. Host scheduling code encodes class, instance, priority, and context flags into GuC submissions or KLVs, while GuC interprets them according to these ABI values.

## Dependencies
It includes `<linux/types.h>` for fixed-width fields.

## Integration points
GuC submission setup, KLV configuration, context registration, and engine resource reporting consume these constants. The KLV ABI includes this header for scheduler-related keys.

## Risks
Engine class numbers and priority values are firmware-facing. Incorrect class mapping can schedule work on the wrong engine type or make resources invisible. `GUC_ID_UNKNOWN` is all bits set, so callers must avoid treating it as a valid ID.

## Test/build signals
Build coverage comes from scheduler and KLV code. Runtime signals include successful context registration, expected engine-class resource masks, and correct priority behavior for KMD and normal clients.
