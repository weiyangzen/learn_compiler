# Research: sources/linux/drivers/usb/usbip/vudc_sysfs.c

## Purpose
`vudc_sysfs.c` exposes virtual UDC sysfs controls for USB/IP attachment state. It provides a binary device descriptor attribute, a writable `usbip_sockfd` attachment control, and a readable `usbip_status` status file.

## Important APIs/data structures
`get_gadget_descs()` synthesizes a standard `GET_DESCRIPTOR` control request to the bound gadget driver and caches the resulting `struct usb_device_descriptor` in `udc->dev_desc`. `dev_desc_read()` exposes that cached descriptor through `BIN_ATTR_RO(dev_desc)`. `usbip_sockfd_store()` is the main control path: it parses a socket fd, looks it up with `sockfd_lookup()`, creates `v_rx_loop` and `v_tx_loop` kthreads, updates `struct usbip_device` socket/thread/status fields, and starts the transfer timer.

## Control flow
Descriptor reads require `udc->desc_cached`; otherwise they return `-ENODEV`. Writing a non-negative fd to `usbip_sockfd` requires a bound and pulled-up gadget, no existing connection, and USB/IP status `SDEV_ST_AVAILABLE`. It validates that the fd is a stream socket, creates RX and TX kthreads while locks are dropped, stores socket and task pointers under locks, sets `SDEV_ST_USED`, starts timing, marks the UDC connected, and wakes both threads. Writing `-1` requires an active connection in `SDEV_ST_USED` and signals `VUDC_EVENT_DOWN`.

## Dependencies
This file depends on Linux sysfs attribute helpers, kthreads, sockets, USB gadget setup callbacks, and USB/IP status/event fields. It also depends on transfer and thread entry points from `vudc_transfer.c`, `vudc_rx.c`, and `vudc_tx.c`.

## Integration points
`vudc_groups` is consumed by the platform driver in `vudc_main.c`. The socket handoff is the bridge from userspace USB/IP tooling into the kernel RX/TX loops. `get_gadget_descs()` integrates with the gadget driver's `setup()` callback and endpoint-zero request queue.

## Risks
This file has several lock transitions around socket lookup and kthread creation. Incorrect ordering could leave sockets, task references, or status fields inconsistent. `get_gadget_descs()` assumes the request queue state after calling the gadget setup callback and must avoid overflows when copying descriptor data. Failed TX thread creation after RX creation must stop RX and release the socket.

## Test/build signals
Build signals include successful creation of the sysfs attribute group and binary attribute. Runtime signals include descriptor availability after gadget bind/pullup, successful attach using a stream socket fd, `usbip_status` moving to `SDEV_ST_USED`, RX/TX thread startup, timer start, and disconnect by writing `-1`.
