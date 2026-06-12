# Research: sources/linux/drivers/usb/host/xen-hcd.c

## Purpose
`xen-hcd.c` implements a Xen USB virtual host-controller frontend. It exposes Xen-provided virtual USB 1.1 or 2.0 host controllers to Linux usbcore, translates URBs into Xen USB ring requests with grant-table shared memory, handles connection notifications from the backend, maintains a virtual root hub, and integrates with xenbus state transitions.

## Important APIs and Data Structures
- `struct urb_priv` tracks URB list membership, submit/unlink request IDs, final status, and unlink state.
- `struct rhport_status` and `struct vdevice_status` model virtual root-hub port and attached-device state.
- `struct usb_shadow` stores in-flight Xen URB request copies and associated URBs.
- `struct xenhcd_info` stores pending/in-progress/giveback queues, lock, watchdog timer, root-hub state, xenbus device, grant refs, URB and connection rings, event channel/IRQ, shadow freelist, and error state.
- Root-hub helpers implement connect, suspend, resume, power, disable, reset, descriptor, status, and control behavior.
- Ring helpers `xenhcd_setup_rings()`, `xenhcd_talk_to_backend()`, `xenhcd_do_request()`, `xenhcd_urb_request_done()`, and `xenhcd_conn_notify()` manage Xen frontend protocol traffic.
- `xenhcd_usb20_hc_driver` and `xenhcd_usb11_hc_driver` expose the HCD to usbcore.
- `xenhcd_driver` is the xenbus frontend for `"vusb"`.

## Control Flow
Module init requires a Xen domain, creates the URB-private kmem cache, and registers the xenbus frontend. Probe reads backend `num-ports` and `usb-ver`, creates the matching USB 1.1 or USB 2.0 HCD, initializes shadow IDs and root-hub port count, stores driver data, and calls `usb_add_hcd()`. When the backend reaches InitWait/Initialised/Connected, `xenhcd_connect()` creates shared URB and connection rings, allocates an event channel, binds/request a threaded IRQ, publishes ring refs and event channel in xenstore, preposts connection requests, and switches frontend state to Connected.

URB enqueue allocates `urb_priv`, initializes request IDs, and either submits immediately or queues on `pending_submit_list` if the ring is full or ordered pending work exists. Request mapping grants backend access to transfer buffers and isochronous frame descriptors, encodes pipe metadata, copies control setup packets, and pushes the request. Responses free grants, translate backend status, update actual length/error/start frame, and give the URB back. Dequeue marks the URB unlinked and either moves pending work to giveback, queues an unlink request, or submits the unlink immediately. The watchdog drains pending submits/unlinks and delayed givebacks.

Connection-ring responses update virtual device speed and port change bits, then repost connection requests and poll root-hub status. Hub control reports and mutates virtual port status, completing reset/resume after timeouts checked during `GetPortStatus`.

## Dependencies
The file depends on usbcore HCD APIs, Xen domain detection, xenbus, grant tables, event channels, Xen ring macros, Xen USB protocol definitions in `xen/interface/io/usbif.h`, timers, spinlocks, and slab caches.

## Integration Points
The xenbus device ID is `"vusb"` and module alias is `xen:vusb`. usbcore sees a normal HCD with virtual root hub callbacks and URB enqueue/dequeue methods. The backend protocol integration uses xenstore keys `urb-ring-ref`, `conn-ring-ref`, and `event-channel`; data buffers are shared via grant references. Xen IRQ late-EOI is used for event processing.

## Risks
Protocol errors set `info->error` and effectively shut down future URB submission. Grant references must be released by the backend; failure to end foreign access is treated as a protocol error. Ring-full behavior relies on watchdog timers for progress. `xenhcd_pipe_urb_to_xenusb()` uses a static local `pipe`, which is harmless under the driver's locking assumptions but would be unsafe if called concurrently without serialization. Root-hub state is virtual and must remain consistent with backend connection notifications.

## Test and Build Signals
Build requires Xen frontend and USB HCD support. Runtime validation includes xenbus `"vusb"` probe, successful reading of backend properties, ring/event-channel setup, frontend transition to Connected, root hub with expected port count, connection notification handling, successful control/bulk/interrupt/isoc URB round trips, and clean backend close/remove paths without leaked grants.
