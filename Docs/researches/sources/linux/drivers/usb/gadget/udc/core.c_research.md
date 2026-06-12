# Research: sources/linux/drivers/usb/gadget/udc/core.c

## Purpose
`core.c` implements the Linux USB gadget UDC framework. It provides exported endpoint and gadget helper APIs, manages UDC registration and removal, binds gadget function drivers to available device controllers through a custom bus, exposes UDC state through sysfs, mediates connect/disconnect/VBUS transitions, and supplies DMA mapping helpers for gadget requests.

## Important APIs and Data Structures
The central private object is `struct usb_udc`, which ties a `usb_gadget_driver` to a `usb_gadget`, class device, list node, VBUS state, started/connect policy state, VBUS work item, and `connect_lock`. Global state includes `udc_list`, `udc_lock`, `gadget_id_numbers`, `udc_class`, and `gadget_bus_type`.

Exported endpoint APIs include `usb_ep_set_maxpacket_limit()`, `usb_ep_enable()`, `usb_ep_disable()`, `usb_ep_alloc_request()`, `usb_ep_free_request()`, `usb_ep_queue()`, `usb_ep_dequeue()`, `usb_ep_set_halt()`, `usb_ep_clear_halt()`, `usb_ep_set_wedge()`, `usb_ep_fifo_status()`, and `usb_ep_fifo_flush()`.

Exported gadget APIs include frame/wakeup/power/VBUS helpers, `usb_gadget_connect()`, `usb_gadget_disconnect()`, `usb_gadget_deactivate()`, `usb_gadget_activate()`, DMA map/unmap helpers under `CONFIG_HAS_DMA`, `usb_gadget_giveback_request()`, `gadget_find_ep_by_name()`, `usb_gadget_ep_match_desc()`, `usb_gadget_check_config()`, `usb_gadget_set_state()`, `usb_udc_vbus_handler()`, `usb_gadget_udc_reset()`, gadget initialization/add/delete functions, and gadget driver register/unregister functions.

## Control Flow
UDC providers initialize a `usb_gadget` with `usb_initialize_gadget()` or `usb_add_gadget_udc_release()`, then `usb_add_gadget()` creates a `struct usb_udc`, adds it to `udc_list`, creates class and gadget devices, assigns a gadget ID, and creates the UDC-to-gadget sysfs link. Gadget function drivers register with `usb_gadget_register_driver_owner()`, which registers a driver on the `gadget` bus. The bus match function selects an unbound UDC, optionally matching `driver->udc_name`.

Binding is handled by `gadget_bind_driver()`: it marks the function driver bound under `udc_lock`, sets the UDC speed limit, calls the function driver's `bind()`, starts the hardware via `gadget->ops->udc_start()`, enables asynchronous callbacks, allows connect, and connects according to current VBUS. Error paths undo callbacks, stop hardware, unbind, and clear binding state. Unbinding disables connect, cancels VBUS work, disconnects pullup, disables asynchronous callbacks, synchronizes IRQ when present, calls function `unbind()`, stops the UDC, clears binding state, and emits a UDC uevent.

Endpoint helper flow is mostly validation plus dispatch to `ep->ops`. Request queueing rejects non-EP0 requests on disabled endpoints and then calls the UDC `queue()` op. Giveback traces activity and invokes the request completion callback. Connect/disconnect/deactivate/activate all serialize through `connect_lock` and preserve desired `gadget->connected` state when hardware cannot currently be pulled up.

## Dependencies
The file depends on Linux device model, class and bus registration, IDA, list and mutex primitives, workqueues, DMA mapping, stack/vmalloc checks, USB core types, USB gadget API, and local UDC trace events from `trace.h`. It relies on UDC drivers implementing `struct usb_ep_ops` and `struct usb_gadget_ops` callbacks consistently.

## Integration Points
UDC hardware drivers call `usb_add_gadget_udc*()` and `usb_del_gadget_udc()` to join or leave the framework. Gadget function drivers register through `usb_gadget_register_driver_owner()` and are matched through the `gadget` bus. Userspace observes and controls UDCs through the `udc` class sysfs attributes `srp`, `soft_connect`, `state`, `function`, speed attributes, and capability booleans. VBUS-aware UDC drivers report changes with `usb_udc_vbus_handler()`, which schedules work because pullup/disconnect paths may sleep.

## Risks
Lock ordering is critical: `udc_lock` protects UDC list and driver binding state, while `connect_lock` protects start/connect/deactivate state. Callback suppression during unbind depends on UDC drivers honoring `udc_async_callbacks()`. Request mapping rejects vmalloc and stack buffers for non-SG DMA; callers relying on implicit mapping must provide DMA-capable memory. `soft_connect_store()` can start/stop hardware from sysfs, so UDC ops must tolerate repeated or externally triggered transitions. Driver binding failures must unwind in the correct order to avoid a driver marked bound without a started UDC.

## Test and Build Signals
Build signals include exported symbol availability for gadget drivers and successful class/bus registration through `subsys_initcall()`. Runtime signals include UDC devices under `/sys/class/udc`, gadget bus matching, function driver bind/unbind uevents, correct `state` sysfs notifications, successful endpoint enable/queue/giveback traces, DMA mapping failures for invalid buffers, and clean removal with VBUS work canceled and IDA IDs freed.
