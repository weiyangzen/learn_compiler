# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hnae.c

## Purpose

This file implements the Hisilicon Network Acceleration Engine framework glue used by HNS Ethernet drivers. It owns the HNAE class device, acceleration-engine registration, handle lookup by firmware node, queue and ring descriptor allocation, default RX buffer management, notifier dispatch, and handle reinitialization.

## Important APIs/Data Structures

- `hnae_ae_register()` and `hnae_ae_unregister()` publish and remove an AE device under the `hnae` class.
- `hnae_get_handle()` and `hnae_put_handle()` are the main consumer-facing APIs for acquiring and releasing a set of HNAE queues for a firmware node and port.
- `hnae_reinit_handle()` tears down and rebuilds all queues on an existing handle, optionally calling the AE reset callback.
- `struct hnae_ring`, `struct hnae_queue`, `struct hnae_handle`, `struct hnae_ae_dev`, and `struct hnae_buf_ops` come from `hnae.h` and are manipulated here.
- `hnae_bops` is the default buffer operation table, allocating pages for RX descriptors and DMA mapping descriptor buffers.
- `ae_chain` is a raw notifier chain used to notify registered consumers when an AE registers.

## Control Flow

- Module initialization registers the `hnae` device class with `subsys_initcall(hnae_init)`, and module exit unregisters it.
- AE providers call `hnae_ae_register()`, which validates mandatory callbacks, assigns a class-device name, registers the class device, initializes the handle list and lock, and notifies `ae_chain` with `HNAE_AE_REGISTER`.
- Handle consumers call `hnae_get_handle()`. The file finds an AE by matching the supplied firmware node against registered class devices, calls the provider's `get_handle()`, attaches owner/buffer metadata, initializes every queue, pins the provider module, and links the handle into the AE handle list.
- Queue initialization initializes TX then RX rings. Ring initialization allocates descriptor control blocks, allocates and DMA maps the descriptor table, and preallocates RX buffers.
- `hnae_put_handle()` reverses handle acquisition: queues are finalized, optional AE reset runs, the handle is removed from the provider list, provider `put_handle()` runs, and module/device references are dropped.
- Error paths unwind partially initialized queues and release the class-device reference returned by `class_find_device()`.

## Dependencies

- Kernel DMA, page allocation, skb freeing, class devices, notifier chains, RCU list operations, and module reference accounting.
- `hnae.h` supplies ring descriptors, queue/handle declarations, descriptor helpers, bit helpers, and public framework prototypes.
- AE provider callbacks in `struct hnae_ae_ops` supply hardware-specific queue initialization, reset, IRQ control, and handle allocation.
- Firmware matching depends on OF or ACPI fwnode identity stored in the registered AE device.

## Integration Points

- DSAF uses `hnae_ae_register()` through the adapter layer to expose MAC/PPE/RCB resources to higher-level Ethernet code.
- Consumers use `hnae_get_handle()` with a firmware node and port id, then use the returned queues for TX/RX descriptor operation.
- `hnae_register_notifier()` lets other modules learn when an AE becomes available.
- Buffer behavior can be overridden by passing a custom `struct hnae_buf_ops`; otherwise the default page-backed RX buffer allocator is used.

## Risks

- The default RX path assumes page-backed buffers and frees only RX page buffers; TX users that attach SKBs rely on descriptor `type` being set correctly.
- Descriptor allocation uses `kzalloc()` plus `dma_map_single()` rather than coherent allocation, so map/unmap ordering and DMA error handling are important.
- `hnae_get_handle()` returns `ERR_PTR(-ENOMEM)` for any queue-init failure even if the underlying failure was not memory-specific.
- AE matching is pointer identity on fwnodes; firmware-node lifetime and exact fwnode selection must line up between provider and consumer.
- Handle list operations use RCU list primitives under a spinlock, so readers elsewhere must follow compatible synchronization.

## Test/Build Signals

- Build signal: this file exports the HNAE public framework symbols and must compile with the provider's `struct hnae_ae_ops` definitions from `hnae.h`.
- Registration signal: successful `class_register()` and `device_register()` create `hnaeN` class devices.
- Runtime signal: acquiring a handle should allocate descriptors for all TX/RX rings and prepopulate RX ring DMA addresses.
- Failure signal: queue allocation errors should unwind previously initialized queues without leaking descriptor memory or mapped RX pages.
