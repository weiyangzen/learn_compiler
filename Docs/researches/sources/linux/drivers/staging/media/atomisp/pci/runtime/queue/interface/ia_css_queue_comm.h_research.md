# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/queue/interface/ia_css_queue_comm.h

## Purpose
This header defines shared queue location/type constants and the remote queue descriptor used for host, SP, and ISP queue access.

## Important APIs/data structures
Constants include `IA_CSS_QUEUE_LOC_HOST`, `IA_CSS_QUEUE_LOC_SP`, `IA_CSS_QUEUE_LOC_ISP`, `IA_CSS_QUEUE_TYPE_LOCAL`, `IA_CSS_QUEUE_TYPE_REMOTE`, `IA_CSS_MIN_ELEM_COUNT`, and `IA_CSS_DMA_XFER_MASK`. `struct ia_css_queue_remote` stores remote circular-buffer descriptor and element addresses plus location and processor ID.

## Control flow
Higher-level queue initialization copies a remote descriptor into an `ia_css_queue` handle; access helpers then load/store the circular-buffer descriptor and elements based on location.

## Dependencies
It depends on type support and `ia_css_circbuf.h` for queue element/descriptor types.

## Integration points
`ia_css_queue.h` includes this header, and `queue.c`/`queue_access.c` use the constants to select local or remote behavior.

## Risks
Locations and queue types are macros rather than enums to save space, so invalid values can enter handles unless callers validate them. Remote addresses are raw `u32` values and must match the target memory space.

## Test/build signals
Tests should initialize remote host and SP queues, validate minimum element count assumptions for DDR transfers, and ensure unsupported ISP locations return `-ENOTSUPP` in access helpers.
