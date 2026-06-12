# Research: sources/linux/drivers/usb/host/xhci-sideband.c

## Purpose
This file implements the xHCI sideband access helper layer for USB devices whose transfer/event rings are shared with a secondary client. It lets an external client register ownership for one USB interface, add endpoints to a sideband access list, obtain scatter-gather descriptions of xHCI endpoint or event rings, create/remove secondary interrupters, and receive synchronous notification before a sideband transfer ring is freed.

## Important APIs/Data Structures
- Public exported APIs are `xhci_sideband_register()`, `xhci_sideband_unregister()`, endpoint management helpers, event/endpoint buffer getters, secondary interrupter helpers, `xhci_sideband_notify_ep_ring_free()`, and `xhci_sideband_check()`.
- `struct xhci_sideband` is the central state object. This file initializes and updates its `xhci`, `vdev`, `intf`, `type`, `notify_client`, `mutex`, endpoint array, and secondary interrupter pointer.
- `struct xhci_virt_device`, `struct xhci_virt_ep`, `struct xhci_ring`, `struct xhci_segment`, and `struct xhci_interrupter` are xHCI core objects exposed to sideband clients in controlled form.
- `struct sg_table` is used as the handoff format for ring memory. `xhci_ring_to_sgtable()` converts ring segments into an SG table and stores the first segment DMA address in `sg_dma_address(sgt->sgl)`.
- `struct xhci_sideband_event` carries event types such as `XHCI_SIDEBAND_XFER_RING_FREE` to the registered client callback.

## Control Flow
Registration starts in `xhci_sideband_register()`: the USB interface is mapped to its device, bus HCD, xHCI controller, and slot. The function accepts only active xHCI devices with `XHCI_SIDEBAND_VENDOR`, allocates sideband state, then takes `xhci->lock` to reject already-sidebanded virtual devices and attach the sideband pointer to both the new object and `vdev->sideband`.

Endpoint setup flows through `xhci_sideband_add_endpoint()`. Under `sb->mutex`, it verifies a live virtual device, maps the endpoint descriptor to an xHCI endpoint index, rejects stream endpoints, rejects already-claimed endpoint state, then marks both `ep->sideband` and `sb->eps[ep_index]`. Removal uses `xhci_sideband_remove_endpoint()`, validates that the endpoint belongs to this sideband, and delegates to `__xhci_sideband_remove_endpoint()`, which synchronously stops the endpoint before clearing the sideband links.

Ring buffer queries are read-only handoffs. `xhci_sideband_get_endpoint_buffer()` validates that the endpoint has a ring and belongs to the caller, then converts that ring to an SG table. `xhci_sideband_get_event_buffer()` does the same for the sideband secondary interrupter event ring. Interrupter creation/removal is serialized by `sb->mutex`; creation calls `xhci_create_secondary_interrupter()`, records `ip_autoclear`, and later exposes `intr_num` through `xhci_sideband_interrupter_id()`.

Unregistration is the full cleanup path. It locks the sideband mutex, removes all endpoints, removes the interrupter, drops `sb->vdev`, then uses `xhci->lock` to clear `sb->xhci` and `vdev->sideband` before freeing the sideband object.

## Dependencies
- Includes `<linux/usb/xhci-sideband.h>` for the public sideband types and `<linux/dma-direct.h>` for DMA-to-SG helpers.
- Depends on xHCI core internals from `xhci.h`, including virtual devices, endpoint state, rings, segments, interrupters, endpoint-index helpers, stop endpoint commands, and secondary interrupter allocation/removal.
- Uses Linux memory and SG APIs such as `kvmalloc_objs()`, `kzalloc_obj()`, `dma_get_sgtable()`, `sg_alloc_table_from_pages()`, `sg_free_table()`, `kvfree()`, and `kfree()`.
- Uses USB core helpers such as `interface_to_usbdev()`, `bus_to_hcd()`, `usb_lock_device()`, `usb_unlock_device()`, and `usb_offload_check()`.
- Uses mutex guard macros and the xHCI spinlock for different ownership domains.

## Integration Points
- Sideband client drivers call the exported symbols to register for a USB interface, opt endpoints into sideband access, obtain ring mappings, and create a completion-event interrupter.
- xHCI core ring teardown can call `xhci_sideband_notify_ep_ring_free()` so a client can finish or stop touching the ring before it is freed.
- Power-management or controller-management code can call `xhci_sideband_check()` to detect active downstream USB offload state before changing controller resources.
- The endpoint and interrupter paths integrate with xHCI command handling through synchronous stop endpoint commands and secondary interrupter management.

## Risks
- `xhci_ring_to_sgtable()` assumes ring segment memory can be represented as pages and that the first segment DMA address is meaningful to the sideband client; mismatched DMA masks are explicitly called out as a known concern.
- Endpoint ownership is split between `sb->mutex` and `xhci->lock`; callers must respect the intended lifetime rules to avoid use-after-free or stale ring access.
- Stream endpoints are rejected. Clients that expect streams must use a different path or will fail with `-EINVAL`.
- Ring SG tables are allocated for the caller to free. Leaking these tables or using them after endpoint/interrupter removal can corrupt sideband behavior.
- Callback notification is synchronous by contract, so slow client callbacks can delay xHCI ring-free progress.

## Test/Build Signals
- Build coverage requires the xHCI sideband configuration that compiles this file into the xHCI host build.
- Link/build signals include all `EXPORT_SYMBOL_GPL()` APIs resolving against `xhci.h` internals and `<linux/usb/xhci-sideband.h>` declarations.
- Runtime signals include successful sideband registration for a valid xHCI slot, `-EBUSY` for duplicate device or endpoint ownership, `-EINVAL` for stream endpoints, non-NULL SG tables for valid endpoint/event rings, and clean endpoint/interrupter removal during unregister.
- Error-path testing should cover allocation failures in `xhci_ring_to_sgtable()`, missing `vdev`, missing interrupter, and stop-endpoint failures that propagate from `xhci_stop_endpoint_sync()`.
