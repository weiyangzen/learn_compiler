# Research: sources/linux/drivers/virtio/virtio_mem.c

## Purpose
This file implements the virtio-mem driver, which dynamically plugs and unplugs guest physical memory under host control. It translates virtio memory-size requests into Linux memory hotplug operations, tracks which pieces of the device region are plugged, and coordinates with page onlining/offlining so unplugged ranges are kept inaccessible.

## Important APIs and Data Structures
The central object is `struct virtio_mem`, containing the virtio device, request virtqueue, current/requested sizes, memory-region geometry, memory-hotplug resources, retry timer, notifiers, and mode-specific state. The driver supports Sub Block Mode using `enum virtio_mem_sbm_mb_state`, `mb_states`, and `sb_states`, and Big Block Mode using `enum virtio_mem_bbm_bb_state` and `bb_states`. Externally relevant entry points are the `virtio_driver` callbacks `virtio_mem_probe()`, `virtio_mem_remove()`, `virtio_mem_config_changed()`, and PM `freeze`/`restore`. Internal protocol helpers include `virtio_mem_send_plug_request()`, `virtio_mem_send_unplug_request()`, `virtio_mem_send_unplug_all_request()`, and, for vmcore, `virtio_mem_send_state_request()`.

## Control Flow
Probe allocates `struct virtio_mem`, creates the single `guest-request` virtqueue, reads immutable config fields, chooses SBM or BBM based on memory-block and device-block sizes, reserves the device resource, registers a dynamic memory group, installs memory/PM/online-page callbacks, marks the device ready, and queues the work item. The workqueue refreshes config after host notifications, cleans pending partially failed work, compares `requested_size` with `plugged_size`, and dispatches to SBM or BBM plug/unplug paths. Plugging sends a host plug request first, then adds memory via `add_memory_driver_managed()`. Unplugging prefers offline or movable memory, fake-offlines pages with `alloc_contig_range()`, asks the host to unplug, and removes memory blocks or big blocks when fully unplugged. Transient failures use an exponential `hrtimer` retry; unknown errors mark the device broken.

## Dependencies
The driver depends on the virtio core/config APIs, vring/virtqueue APIs, Linux memory hotplug, memory block sizing, memory groups, page offline flags, contiguous allocation, workqueues, timers, ACPI NUMA PXM translation when available, suspend/hibernate notifiers, and optional `/proc/vmcore` callbacks.

## Integration Points
It integrates with the virtio memory device ID `VIRTIO_ID_MEM` and feature negotiation for `VIRTIO_MEM_F_ACPI_PXM`, `VIRTIO_MEM_F_UNPLUGGED_INACCESSIBLE`, and `VIRTIO_MEM_F_PERSISTENT_SUSPEND`. The memory notifier enforces valid onlining/offlining transitions and updates online/offline accounting. The global online-page callback keeps unplugged pages fake-offline while allowing plugged pages to enter the buddy allocator. Kdump mode disables hotplug and exposes plugged-state information to vmcore code. PM hooks reset and rebuild the request virtqueue while blocking unsupported hibernation and suspend cases.

## Risks
This file is highly stateful and races with user-triggered memory online/offline operations, so lock ordering around `hotplug_mutex`, memory notifiers, and `add_memory()`/`remove_memory()` is critical. Partial host failures can leave blocks in `PLUGGED`, partial, or fake-offline states that must be retried safely. Incorrect SBM/BBM geometry or resource reservation can make memory unusable. Unplugging online memory depends on page migratability and `alloc_contig_range()` behavior, so busy or pinned pages commonly produce retry paths. Removal cannot reliably reclaim memory already added to the system, and the driver warns instead of forcing unsafe cleanup.

## Test and Build Signals
Build coverage requires virtio, memory hotplug, and the relevant optional NUMA/vmcore/PM configs. Runtime signals include successful creation of the `guest-request` virtqueue, log lines for region/block sizes, correct response to host `requested_size` changes, memory appearing as driver-managed hotplug memory, clean retry behavior for `-EBUSY`, `-ETXTBSY`, and `-ENOMEM`, denied hibernation, and vmcore RAM filtering in kdump kernels.
