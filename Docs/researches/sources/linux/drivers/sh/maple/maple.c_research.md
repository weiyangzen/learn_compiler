# Research: sources/linux/drivers/sh/maple/maple.c

## Purpose
Implements the Sega Dreamcast Maple bus core: bus registration, device discovery, packet queueing, DMA command block construction, VBLANK/DMA interrupt bottom halves, hotplug handling, and exported APIs for Maple peripheral drivers.

## Important APIs/Data Structures
Exports `maple_driver_register`, `maple_driver_unregister`, `maple_getcond_callback`, and `maple_add_packet`. Core state includes `maple_waitq`, `maple_sentq`, `maple_sendbuf`, `baseunits`, `subdevice_map`, `checked`, `empty`, and `maple_queue_cache`. Important functions include `maple_send`, `maple_dma_handler`, `maple_vblank_handler`, `maple_response_devinfo`, `maple_response_none`, and `maple_bus_init`.

## Control Flow
Init registers a root device, the Maple bus, an unsupported fallback driver, DMA buffers, DMA/VBLANK IRQ handlers, and base unit devices for each port. Initial DEVINFO packets are queued and sent. VBLANK work periodically queues GETCOND or DEVINFO requests and triggers DMA. DMA completion work parses responses, attaches new devices, detaches removed devices, calls driver callbacks for data transfers, handles file errors, rescans incomplete ports, and sends the next packet batch. Packet submission fills per-device `mapleq` entries, while `maple_build_block` serializes them into the DMA buffer.

## Dependencies
Depends on Dreamcast Maple hardware registers, system ASIC events, SH DMA/cache helpers, Linux bus/device model, workqueues, IRQs, lists, mutexes, slab caches, and `<linux/maple.h>` protocol definitions.

## Integration Points
Creates a `maple` bus type matched by function bitmasks. Peripheral drivers register through `maple_driver_register` and use `maple_add_packet` plus optional GETCOND callbacks. Hardware integration uses `MAPLE_*` registers and Dreamcast VBLANK/DMA events.

## Risks
Global queues and hardware registers make ordering important; DMA must be idle before rebuilding buffers. Hotplug detection handles flaky empty/remove reports and relies on busy states. Cleanup exists only for init failures; there is no module exit path in this file. Cache flush/invalidate sizes and physical DMA buffer setup are architecture-sensitive.

## Test/Build Signals
Build with `CONFIG_MAPLE` on Dreamcast/SH headers. Runtime signals include successful bus registration, initial port scan, VBLANK-triggered polling, DMA interrupt processing, device attach/detach, GETCOND callbacks, packet completion wakeups, and failure cleanup for IRQ/cache/buffer allocation paths.
