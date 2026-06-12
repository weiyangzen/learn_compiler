# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_log_abi.h

## Purpose
This header defines GuC log buffer types and the shared-memory state structure used by GuC logging.

## Important APIs/data structures
- `enum guc_log_type` names logging channels such as crash dump, debug, capture, and ADS.
- `GUC_LOG_BUFFER_TYPE_MAX` gives the number of log buffer classes.
- `struct guc_log_buffer_state` records read/write pointers, buffer size, sampled counter fields, wrap count, flush-to-file markers, and reserved fields.

## Control flow
The header has no executable code. GuC writes log data and updates buffer state, while host code reads pointers and counters to drain each log buffer and detect wraps or flush boundaries.

## Dependencies
It includes `<linux/types.h>` for fixed-width state fields.

## Integration points
GuC log allocation, debugfs log dumping, crash capture, and firmware diagnostic paths use this shared state layout to coordinate producer/consumer positions.

## Risks
Producer and consumer offsets must be interpreted with the buffer size from the same state structure. Wrap and flush markers are shared firmware ABI, so changing field order or meaning can corrupt log extraction.

## Test/build signals
Compile coverage is log management code including the enum and state structure. Runtime signals are readable GuC logs, advancing producer offsets, correct wrap handling, and no stale or out-of-range read offsets.
