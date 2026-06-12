# Research: sources/linux/drivers/rapidio/devices/rio_mport_cdev.c

## Purpose
This file implements the generic `/dev/rio_mportN` character-device interface for RapidIO master ports. It lets user space perform local and remote maintenance reads/writes, map inbound and outbound RapidIO windows, allocate DMA-coherent buffers, submit RapidIO DMA transfers when DMAEngine support is enabled, receive doorbell and port-write events, send doorbells through `write()`, and dynamically add or remove RapidIO device objects.

## Important APIs and Data Structures
- `struct mport_dev` represents one character device bound to a `struct rio_mport`; it owns the `cdev`, device node, property cache, open-file list, event filter lists, mappings, and default DMA channel.
- `struct mport_cdev_priv` is per-open-file state with event FIFO, wait queue, fasync queue, doorbell/port-write filters, event mask, and optional per-file DMA channel/request list.
- `struct rio_mport_mapping` tracks inbound, outbound, and DMA mappings with RapidIO address, physical handle, virtual address, owning file, direction, size, and `kref`.
- `struct mport_dma_req` tracks an in-flight DMAEngine request, pinned pages or internal mapping, SG table, cookie, completion, direction, and status.
- File operations include `.open`, `.release`, `.poll`, `.read`, `.write`, `.mmap`, `.fasync`, and `.unlocked_ioctl`.
- IOCTL handling covers `RIO_MPORT_MAINT_*`, `RIO_MAP_*`, `RIO_UNMAP_*`, `RIO_ALLOC_DMA`, `RIO_FREE_DMA`, `RIO_TRANSFER`, `RIO_WAIT_FOR_ASYNC`, `RIO_ENABLE_*`, `RIO_DISABLE_*`, `RIO_SET_EVENT_MASK`, `RIO_GET_EVENT_MASK`, `RIO_DEV_ADD`, and `RIO_DEV_DEL`.

## Control Flow
Module initialization registers a device class, allocates a character-device major for `RIO_MAX_MPORTS`, and registers a `class_interface` on `rio_mport_class`. When the RapidIO core adds an mport device, `mport_add_mport()` creates an `mport_dev`, initializes locks/lists/properties, registers `rio_mportN`, queries mport attributes, and stores it in the global list. Removal marks the device inactive, terminates DMA, unregisters the cdev, signals async clients, releases mappings, releases doorbell registrations, and drops the device reference.

Opening a cdev validates the minor, checks active state, allocates per-file state, creates an event FIFO, initializes optional DMA bookkeeping, and links the file into the mport's open-file list. Release unwinds DMA, event filters, mappings owned by the file, fasync, file-list membership, and references.

Maintenance IOCTLs copy a `rio_mport_maint_io` descriptor, validate 32-bit alignment and bounds, allocate a temporary buffer, and call either local config helpers or remote mport config helpers. Mapping IOCTLs create or reuse outbound windows through `rio_map_outb_region()` and inbound DMA-coherent buffers through `rio_map_inb_region()`, with `mmap()` converting returned handles into user mappings. Event filter IOCTLs register inbound doorbell ranges and port-write filters, then event handlers enqueue `struct rio_event` records into each matching file FIFO. `read()` drains events; `write()` accepts doorbell events and sends them via `rio_mport_send_doorbell()`.

With `CONFIG_RAPIDIO_DMA_ENGINE`, transfer IOCTLs pin user pages or use an allocated internal DMA mapping, build SG tables, map them for DMA, prepare RapidIO DMA transactions with `rio_dma_prep_xfer()`, submit through DMAEngine, and handle synchronous, fire-and-forget, or asynchronous completion. Async transfers are returned as cookies and later waited on by `RIO_WAIT_FOR_ASYNC`.

## Dependencies
The driver depends on the RapidIO core, `rio_mport_class`, mport operation wrappers, doorbell and port-write handler APIs, Linux char-device infrastructure, user-copy helpers, wait queues, kfifo, VM/mmap helpers, DMA mapping, and optionally DMAEngine. It includes `../rio.h` for internal RapidIO helpers used when dynamically adding or removing devices and networks.

## Integration Points
The class interface is the main integration point: every registered `rio_mport` can gain a `/dev/rio_mportN` node. Hardware-specific mport drivers provide the actual `map_inb`, `map_outb`, `cread`, `cwrite`, `dsend`, `query_mport`, and DMA provider operations. User-space ABI structures come from `linux/rio_mport_cdev.h`. Dynamic device addition integrates with `rio_bus_type`, `rio_attach_device()`, `rio_add_device()`, `rio_del_device()`, `rio_alloc_net()`, and `rio_free_net()`.

## Risks
- The user ABI is broad and manipulates fabric configuration, mappings, DMA, and device model state, so validation mistakes have high impact.
- Mapping lifetime is split across file ownership, VMA open/close, and explicit free IOCTLs; incorrect refcounting can leak or prematurely unmap windows.
- DMA code must handle pinned pages, internal coherent buffers, async callbacks, timeouts, and file release races.
- The event FIFO depth is only ten events per file, so bursts can overflow and drop events.
- The IOCTL switch contains a duplicate unreachable `return rio_mport_obw_free()` after the first outbound unmap return.
- Several paths return success even when a requested filter or mapping handle is not found, which may be intentional ABI tolerance but can hide user mistakes.

## Test and Build Signals
Build tests should cover both `CONFIG_RAPIDIO_DMA_ENGINE=y` and `n`, because several IOCTLs become `-ENODEV` stubs without DMAEngine. Runtime tests need at least one registered mport and should cover cdev creation/removal, open after removal returning `-ENODEV`, maintenance access bounds checking, inbound/outbound map and mmap lifetimes, event mask/filter behavior for doorbells and port-writes, doorbell send via `write()`, DMA sync/async/fire-and-forget transfers, async wait timeout handling, and cleanup while file descriptors remain open.
