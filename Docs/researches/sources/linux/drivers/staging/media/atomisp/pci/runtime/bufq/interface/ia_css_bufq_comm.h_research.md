# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/bufq/interface/ia_css_bufq_comm.h

## Purpose
Defines shared queue IDs and queue-count constants for host/SP buffer queue communication.

## Important APIs/Data Structures
`enum sh_css_queue_id` defines queues A through H and `SH_CSS_INVALID_QUEUE_ID`. Macros define `SH_CSS_MAX_NUM_QUEUES`, dynamic buffers per thread, and reserved parameter-set queue IDs A and B.

## Control Flow
No executable flow. Queue mapping code uses these constants to allocate dynamic buffer queues.

## Dependencies
Includes `system_global.h` for SP/thread sizing context.

## Integration Points
Included by `ia_css_bufq.h` and buffer queue implementation.

## Risks
Queues A and B are reserved for parameter sets; dynamic allocation must start at queue C. Queue H is used for metadata.

## Test/Build Signals
Compile catches enum/macro references. Queue mapping tests should verify reserved IDs and metadata queue capacity.
