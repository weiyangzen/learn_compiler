# Research: sources/linux/drivers/firewire/core-iso.c

## Purpose
This file implements FireWire isochronous buffer management, iso context wrappers, completion flushing/stopping, and client-side management of bus isochronous channel and bandwidth resources through the IRM node.

## Important APIs/Data Structures
Exported APIs include `fw_iso_buffer_init()`, `fw_iso_buffer_destroy()`, `__fw_iso_context_create()`, `fw_iso_context_destroy()`, `fw_iso_context_start()`, `fw_iso_context_queue()`, `fw_iso_context_queue_flush()`, `fw_iso_context_flush_completions()`, `fw_iso_context_stop()`, and `fw_iso_resource_manage()`. Internal helpers allocate page arrays, DMA-map them, search DMA offsets, compare-swap bandwidth and channel CSR registers, and deallocate channels after partial allocation failure.

## Control Flow
Buffer setup allocates zeroed DMA32 pages, maps each page for the requested DMA direction, and tears everything down on failure. Iso context APIs are thin trace-emitting wrappers around `fw_card_driver` callbacks. Resource management reads the current IRM node under card lock, tries channel allocation across high and low channel masks, then allocates bandwidth; on bandwidth failure it releases an allocated channel. Deallocation attempts channel and bandwidth independently.

## Dependencies
The file depends on DMA mapping, bulk page allocation/release, workqueue-aware iso context state, FireWire constants, card-driver callbacks, `fw_run_transaction()` for CSR compare-swap operations, and trace events. Resource management uses `CSR_BANDWIDTH_AVAILABLE`, `CSR_CHANNELS_AVAILABLE_HI`, and `CSR_CHANNELS_AVAILABLE_LO`.

## Integration Points
`core-cdev.c` uses the buffer and context APIs for userspace mmap and iso ioctls. `core-card.c` uses `fw_iso_resource_manage()` to allocate the broadcast channel when the local node acts as IRM. Controller drivers provide the actual iso context operations in `struct fw_card_driver`.

## Risks
DMA mapping failures require exact unwind; the source unmaps with `buffer->direction` in an early failure path before assigning it, which is worth checking against actual initialized state. `fw_iso_buffer_lookup()` treats offset 0 as no match because it requires `offset > 0`, which may be intentional for completion semantics but is a boundary risk. Resource allocation races with bus generations and returns `-EAGAIN` on stale allocations, so callers must reschedule on bus reset.

## Test/Build Signals
Build signals are successful `firewire-core.o` linking and exported symbol resolution for protocol drivers. Runtime signals include iso mmap success, DMA map/unmap balance, trace events for queue/start/stop, and correct channel/bandwidth behavior across bus resets. KUnit coverage in this subset does not directly test this file.
