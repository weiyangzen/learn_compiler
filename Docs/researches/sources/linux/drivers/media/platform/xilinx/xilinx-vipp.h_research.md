# Research: sources/linux/drivers/media/platform/xilinx/xilinx-vipp.h

## Purpose
This header defines the composite Xilinx Video IP device container used by the graph-building platform driver.

## Important APIs/data structures
`struct xvip_composite_device` owns the top-level `v4l2_device`, `media_device`, backing `device`, async notifier, list of DMA channels, and aggregate V4L2 capabilities.

## Control flow
There is no standalone control flow. The structure is allocated at composite probe time, then populated by V4L2/media initialization, DMA discovery, async graph parsing, and notifier completion.

## Dependencies
The header depends on Linux lists/mutex includes and media/V4L2 async, control, device, and media-device types.

## Integration points
`xilinx-vipp.c` is the primary consumer and owner. `xilinx-dma.c` stores a pointer to this structure in each `xvip_dma`, uses its device pointer for DMA channel requests, and uses its V4L2/media devices for video node registration.

## Risks
The structure centralizes object lifetimes; notifier, media device, V4L2 device, and DMA list cleanup must happen in the correct order. Capability aggregation depends on all DMA ports being parsed before userspace queries video nodes.

## Test/build signals
Compilation of the composite module validates field users. Runtime signals include a registered media device named “Xilinx Video Composite Device” and video nodes whose capabilities reflect the parsed DMA ports.
