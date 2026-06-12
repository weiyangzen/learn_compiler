# Research: sources/linux/drivers/usb/gadget/udc/dummy_hcd.c

## Purpose
`dummy_hcd.c` implements a loopback USB host controller plus USB gadget device controller emulator. It lets a gadget function driver and a host-side USB driver communicate inside one kernel without physical USB hardware. It registers paired platform devices: a dummy HCD root hub and a dummy UDC gadget controller, then transfers data between host URBs and gadget requests through a timer-driven software model.

## Important APIs and Data Structures
Module parameters are `is_super_speed`, `is_high_speed`, and `num`, controlling emulated speed and number of controllers. Gadget-side objects are `struct dummy_ep`, `struct dummy_request`, and `struct dummy`. Host-side objects are `struct dummy_hcd` and `struct urbp`. `struct dummy` contains the shared spinlock, endpoint array, embedded `usb_gadget`, current gadget driver, emulated FIFO request, device status, pullup/suspend/interrupt flags, and pointers to high-speed and super-speed HCD halves.

Endpoint capabilities are described by `ep_info[]`, with ep0, fixed bulk/interrupt endpoints, and generic configurable endpoints. Gadget callbacks are grouped in `dummy_ep_ops` and `dummy_ops`. Host callbacks are grouped in the `hc_driver dummy_hcd`, including URB enqueue/dequeue, root hub status/control, suspend/resume, frame number, and stream allocation/free.

## Control Flow
Module init validates parameters, allocates platform devices and shared `struct dummy` objects, registers the HCD and UDC platform drivers, then adds HCD devices before UDC devices. HCD probe creates a USB2 HCD and, when super-speed is requested, a shared USB3 HCD. UDC probe initializes the embedded gadget, endpoint list, speed limits, and registers with `usb_add_gadget_udc()`.

On the gadget side, function driver bind calls `dummy_udc_start()`, which stores the gadget driver and resets status. Pullup changes call `dummy_pullup()`, which updates emulated root-hub port state and polls the root hub. Endpoint enable validates descriptor type, direction, speed-specific maxpacket rules, and stream usage before accepting the descriptor. Queued gadget requests are appended to endpoint queues, with a small immediate FIFO fast path for short IN requests.

On the host side, `dummy_urb_enqueue()` wraps URBs in `struct urbp`, validates streams, links URBs to endpoints, stores the active `usb_device`, queues the URB, and starts a high-resolution timer. `dummy_timer()` models one frame of bandwidth, finds the matching gadget endpoint for each URB, handles setup/control requests on ep0, copies data between URB buffers or SG lists and gadget request buffers in `transfer()`, gives completed gadget requests back through `usb_gadget_giveback_request()`, and gives completed URBs back through `usb_hcd_giveback_urb()`.

Root hub control is implemented in `dummy_hub_control()`, which handles hub descriptors, BOS descriptor for USB3, port power, reset, suspend/resume, link-state requests, status-change bits, and error responses. Link state is recomputed by `set_link_state()` and `set_link_state_by_speed()` based on pullup, UDC suspend, root hub state, reset, power, and speed.

## Dependencies
The file depends on Linux module/platform APIs, hrtimers, USB gadget core, USB HCD core, URB/SG helpers, root hub constants, and byte-order helpers. It integrates with the generic UDC core through `usb_add_gadget_udc()`, `usb_gadget_udc_reset()`, request giveback, and gadget ops. It integrates with USB host core through `usb_create_hcd()`, `usb_add_hcd()`, URB link/unlink/giveback helpers, root hub polling, and HCD flags.

## Integration Points
The key integration point is the shared `struct dummy` connecting UDC endpoint queues to HCD URB queues under one spinlock. Gadget function drivers see a normal `dummy_udc` UDC. Host drivers see a normal root hub with one emulated downstream port. Sysfs exposes a gadget `function` attribute and an HCD `urbs` attribute. SuperSpeed streams are emulated through `dummy_alloc_streams()`, `dummy_free_streams()`, `stream_en_ep`, and packed per-endpoint stream counts.

## Risks
Isochronous transfers are explicitly unsupported and fail. The timer model is approximate: bandwidth, interrupt polling, and link behavior are simplified relative to real hardware. Shared locking spans both host and gadget sides; callbacks intentionally drop the lock, so queue rescans and `callback_usage` synchronization are critical. Control request emulation handles selected standard requests internally and forwards the rest to the gadget driver; mismatches can produce protocol stalls. The immediate FIFO path copies short IN requests and completes the original request before host collection, which is useful for emulation but differs from many real controllers. Multi-controller init has several staged error paths, making cleanup correctness important.

## Test and Build Signals
Build signals include successful compilation with USB gadget and HCD support and module parameters visible for speed/count selection. Runtime signals include `/sys/class/udc/dummy_udc.*`, root hub enumeration, gadget function binding, host-side enumeration of the emulated device, successful control/bulk/interrupt transfers, correct behavior for port reset/suspend/resume, visible pending URBs in the `urbs` attribute, and clean module unload with platform devices, HCDs, UDCs, timers, and shared allocations released.
