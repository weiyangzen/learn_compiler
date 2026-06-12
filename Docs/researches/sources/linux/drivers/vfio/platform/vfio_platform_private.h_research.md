# Research: sources/linux/drivers/vfio/platform/vfio_platform_private.h

## Purpose
This header defines the private data model and helper declarations shared by the VFIO platform bus frontends, common implementation, IRQ implementation, and reset modules.

## Important APIs/data structures
Offset macros define the VFIO platform region offset ABI: `VFIO_PLATFORM_OFFSET_SHIFT`, `VFIO_PLATFORM_OFFSET_MASK`, `VFIO_PLATFORM_OFFSET_TO_INDEX()`, and `VFIO_PLATFORM_INDEX_TO_OFFSET()`. `struct vfio_platform_irq` stores IRQ flags, count, hardware IRQ, eventfd trigger, mask state, lock, and virqfd mask/unmask hooks. `struct vfio_platform_region` stores physical address, size, flags, type, and cached `ioaddr`. `struct vfio_platform_device` embeds `struct vfio_device` and stores regions, IRQs, reset metadata, firmware identifiers, bus callback hooks, and reset policy. `struct vfio_platform_reset_node` describes registered compatible-string reset handlers.

## Control flow
The header does not execute control flow directly, but it defines the contracts used during bus init, common open/close, IRQ setup, reset lookup, and reset module registration. The `module_vfio_reset_handler()` macro emits module init/exit functions that register and unregister reset nodes.

## Dependencies
It depends on Linux interrupt types and VFIO definitions. Reset modules and bus frontends include it to share internal structures that are intentionally not part of the external UAPI.

## Integration points
`vfio_platform.c` and `vfio_amba.c` fill `struct vfio_platform_device`. `vfio_platform_common.c` consumes regions and reset nodes. `vfio_platform_irq.c` consumes IRQ contexts. Reset modules use `module_vfio_reset_handler()` to connect compatible strings to reset functions.

## Risks
The region offset ABI assumes 40 bits for the per-region offset and uses high bits as the region index; changing those macros would break userspace offsets. The reset registration macro creates static node names from function names, so duplicate reset function names in one translation unit would conflict. Cached `ioaddr` ownership is split across common code and reset handlers, so cleanup must unmap all initialized regions.

## Test/build signals
Build signals are successful compilation of all platform VFIO objects and reset modules using this header. Runtime signals include consistent region offsets, reset module aliases of the form `vfio-reset:<compat>`, and correct teardown of IRQ virqfds and MMIO mappings described by these structures.
