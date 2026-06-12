# Research: sources/linux/drivers/dma/dmaengine.c

## Purpose
This file is the core implementation of the Linux DMAEngine subsystem. It manages DMA device/channel registration, channel allocation and balancing, sysfs/debugfs exposure, router integration, unmap-pool management, async descriptor helpers, and public APIs for DMA clients and DMA controller drivers.

## Important APIs/data structures
- Global core state: `dma_device_list`, `dma_list_mutex`, `dma_ida`, `dmaengine_ref_count`, and per-operation `channel_table[]`.
- `struct dma_chan_tbl_ent`: per-CPU lookup table entry for public async transaction channels.
- Device/channel registration APIs:
  - `dma_async_device_register()` / `dma_async_device_unregister()`
  - `dmaenginem_async_device_register()` for devm-managed registration
  - `dma_async_device_channel_register()` / unregister for dynamic channels
- Channel acquisition APIs:
  - `dmaengine_get()` / `dmaengine_put()`
  - `dma_find_channel()`
  - `__dma_request_channel()`, `dma_request_chan()`, `dma_request_chan_by_mask()`
  - `dma_get_slave_channel()`, `dma_get_any_slave_channel()`, `dma_release_channel()`
- Transfer helpers:
  - `dma_sync_wait()`, `dma_wait_for_async_tx()`
  - `dma_run_dependencies()`
  - metadata attach/get/set helpers
  - unmap-pool helpers `dmaengine_get_unmap_data()` / `dmaengine_unmap_put()`

## Control flow
- Early init:
  - `dma_channel_table_init()` allocates per-CPU operation lookup tables for public async transaction types.
  - `dma_bus_init()` creates unmap pools, registers the DMA sysfs class, and initializes debugfs.
- Device registration:
  - `dma_async_device_register()` validates required callbacks against advertised capability bits, assigns a global DMA device ID, registers each channel as a sysfs device, grabs references on behalf of existing public clients if needed, inserts the device into the global list, marks always-private devices, rebalances public channel tables, and creates debugfs state.
  - Unregister tears down debugfs, unregisters channels, marks the device private so it is removed from balancing, frees the global ID, and drops the kref.
- Channel allocation:
  - Public clients call `dmaengine_get()` to hold references to all public channels and populate `channel_table[]`.
  - `dma_find_channel()` is a per-CPU lookup into that balanced table.
  - Exclusive/private clients use `__dma_request_channel()` or `dma_request_chan()`, which scan registered devices, apply capability and optional filter checks, temporarily set `DMA_PRIVATE`, allocate channel resources on first use, and optionally wire sysfs links to slave devices.
  - Router-backed channels store `router` and `route_data`; `dma_chan_put()` calls `route_free()` on release.
- Descriptor helper path:
  - `dma_async_tx_descriptor_init()` initializes descriptor basics.
  - metadata helper functions enforce a single metadata mode per descriptor.
  - `dma_run_dependencies()` walks a linked async_tx dependency chain, submits same-channel successors, and issues pending on the target channel.
- Unmap support:
  - `dmaengine_init_unmap_pool()` creates small mempools keyed by map-count size classes.
  - `dmaengine_unmap()` performs the appropriate page unmaps and returns the unmap object to the pool when its kref reaches zero.

## Dependencies
- Core kernel object/class/sysfs/debugfs infrastructure.
- OF and ACPI DMA request helpers.
- NUMA/per-CPU infrastructure for public channel balancing.
- Async_tx conventions and DMA metadata APIs.
- The private header `"dmaengine.h"` for cookie/callback helpers used by drivers.

## Integration points
- Every DMA controller driver that fills `struct dma_device` and registers with DMAEngine flows through this file.
- Device-tree and ACPI DMA client APIs route through `dma_request_chan()`.
- DMA routers integrate through `chan->router` / `route_data` and `route_free()` callbacks on channel release.
- Sysfs exposes channel statistics (`memcpy_count`, `bytes_transferred`, `in_use`) and symlinks between slave devices and DMA channels.
- Debugfs exposes a global `dmaengine/summary` plus per-device directories.

## Risks
- The core makes heavy use of subtle reference counting between modules, channel clients, and device krefs; driver bugs in register/unregister ordering can leak or race.
- Public/private channel mode is encoded in the capability mask itself and temporary `privatecnt`, which is easy for drivers or maintainers to misuse conceptually.
- `dma_sync_wait()` and `dma_wait_for_async_tx()` are busy waits with fixed 5s timeouts, so hung drivers manifest as CPU spin plus timeout logs.
- Router mappings are freed only on `dma_chan_put()`, so clients that leak channels can also leak routing state.

## Test/build signals
- Capability validation in `dma_async_device_register()` produces immediate errors if a driver advertises an unsupported operation without implementing the corresponding prep callback.
- Sysfs/debugfs registration, DMA IDs, and device/channel naming are visible runtime signals for successful registration.
- The existence of both managed and unmanaged registration APIs signals two expected integration styles for drivers.
