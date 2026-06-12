# Research: sources/linux/drivers/gpu/drm/lima/lima_dlbu.h

## Purpose
This header declares support for the Mali-450 Dynamic Load Balancing Unit used by Lima's PP pipeline.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and `struct lima_device`. The public API includes `lima_dlbu_enable`, `lima_dlbu_disable`, `lima_dlbu_set_reg`, and IP lifecycle functions.

## Control Flow
The header has no runtime flow. PP jobs call enable/disable and register setup depending on whether the submitted frame requests DLBU.

## Dependencies
It depends on Lima device/IP types and register definitions in implementation users.

## Integration Points
`lima_device.c` creates the DLBU IP for Mali-450. `lima_pp.c` programs DLBU for broadcast rendering and uses the reserved GPU virtual address for DLBU data.

## Risks
DLBU is Mali-450-specific and tied to the reserved VA/DMA page managed by `lima_device.c`. Enabling it without the backing page or correct PP broadcast setup would misdirect fragment work.

## Test/Build Signals
Build validates prototypes against `lima_dlbu.c`. Runtime signals include Mali-450 PP jobs with `use_dlbu` completing across multiple PP cores.
