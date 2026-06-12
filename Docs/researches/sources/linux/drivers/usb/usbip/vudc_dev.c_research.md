# Research: sources/linux/drivers/usb/usbip/vudc_dev.c

## Purpose
This file implements the platform-device and USB gadget-facing side of the USB/IP virtual USB device controller. It creates virtual endpoints, registers a gadget UDC, manages endpoint request queues, and defines event callbacks for shutdown/reset/error handling.

## Important APIs and Data Structures
It defines allocation helpers for `urbp`, endpoint lookup via `vudc_find_endpoint()`, gadget ops `vgadget_ops`, endpoint ops `vep_ops`, USB/IP event callbacks, virtual UDC platform allocation helpers, `init_vudc_hw()`, `cleanup_vudc_hw()`, `vudc_probe()`, and `vudc_remove()`. It creates 31 endpoints: ep0 plus 15 IN and 15 OUT endpoints.

## Control Flow
Probe allocates `struct vudc`, initializes gadget fields, builds endpoint objects and queues, initializes locks, sets USB/IP state available, initializes the transfer timer, and registers the gadget UDC. Gadget pullup enables descriptor caching and starts USB/IP event handling; pull-down invalidates descriptors and schedules removal. Endpoint enable records descriptors and maxpacket; disable nukes pending requests. Queue adds gadget requests to endpoint queues; dequeue removes and gives back with `-ECONNRESET`. Shutdown stops RX/TX threads, closes sockets, stops activity, and calls gadget disconnect when needed. Reset stops activity and calls gadget reset.

## Dependencies
The file depends on USB gadget core, platform devices, USB/IP common/event helpers, kthreads, socket fd ownership, endpoint/request APIs, timekeeping, and VUDC helpers implemented in other local files.

## Integration Points
It is called by VUDC platform-driver code in files outside this work item. It uses `get_gadget_descs()`, `v_init_timer()`, and TX/RX/event functions declared in `vudc.h`. Gadget drivers interact through standard `usb_gadget_ops` and `usb_ep_ops`.

## Risks
Request lifetime crosses gadget callbacks, network transfer processing, and shutdown cleanup. Pullup starts event handling only after descriptor extraction, so descriptor failures leave the controller inactive. Shutdown calls gadget disconnect outside the lock after state changes. The source snapshot has indentation oddities but the main risk is concurrency around queues and sockets.

## Test and Build Signals
Build requires USB gadget, platform, and USB/IP VUDC companion objects. Runtime signals include a registered `usbip-vudc` gadget controller, gadget driver bind/unbind, endpoint creation with expected names, request queue/dequeue callbacks, clean pullup/pulldown transitions, and shutdown/reset events draining endpoint and URB queues.
