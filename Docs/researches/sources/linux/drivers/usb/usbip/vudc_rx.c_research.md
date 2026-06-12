# Research: sources/linux/drivers/usb/usbip/vudc_rx.c

## Purpose
`vudc_rx.c` implements the receive side of the USB/IP virtual device controller. It receives USB/IP command PDUs from the TCP socket, converts submit commands into kernel URBs attached to virtual endpoints, handles unlink requests, and queues work for the transfer timer.

## Important APIs/data structures
The central inputs are `struct usbip_header`, `struct usbip_device`, `struct vudc`, `struct urbp`, `struct urb`, and `struct vep`. `alloc_urb_from_cmd()` uses `usb_alloc_urb()`, `usbip_pack_pdu()`, transfer buffer allocation, setup-packet duplication, and pipe direction/type fields. `v_recv_cmd_submit()` attaches an allocated `urbp` to `udc->urb_queue`; `v_recv_cmd_unlink()` searches the same queue and enqueues a TX-side unlink response if the target is already gone.

## Control flow
`v_rx_loop()` repeatedly calls `v_rx_pdu()` until a kthread stop request or USB/IP event occurs. `v_rx_pdu()` reads one header from `ud->tcp_socket`, converts endian layout to host order, verifies the device status is `SDEV_ST_USED`, and dispatches either `USBIP_CMD_SUBMIT` or `USBIP_CMD_UNLINK`. Submit handling finds the endpoint by address, validates isochronous packet counts, allocates and initializes the URB, receives any transfer and ISO metadata payloads, kicks the transfer timer, and appends the URB wrapper to the queue. Unlink handling marks a queued URB as unlinked and retargets its sequence number to the unlink command, or immediately enqueues `RET_UNLINK` when no matching queued URB exists.

## Dependencies
The file depends on `usbip_common.h` socket receive helpers, USB core URB allocation and pipe conventions, Linux list/spinlock/kthread APIs, and `vudc.h` helpers such as `alloc_urbp()`, `free_urbp_and_urb()`, `vudc_find_endpoint()`, `v_kick_timer()`, and TX enqueue functions.

## Integration points
The RX loop is created by the sysfs socket handoff in `vudc_sysfs.c`. Submit commands feed `udc->urb_queue`, which `vudc_transfer.c` consumes from the timer callback. Unlink and completed-error paths feed `vudc_tx.c` through `v_enqueue_ret_unlink()` and the TX waitqueue.

## Risks
Protocol correctness is sensitive to endpoint lookup, PDU endian correction, transfer-buffer length, and ISO packet validation. The code intentionally sets only enough pipe metadata for USB/IP helpers, so assumptions in shared USB helpers can break it. Locking spans both UDC state and TX queue updates; ordering mistakes could race with the transfer timer or TX thread.

## Test/build signals
Build signals are successful compilation against USB/IP common helpers and virtual UDC declarations. Runtime signals include accepting `CMD_SUBMIT`, correctly receiving data payloads, rejecting nonexistent endpoints with TCP error events, processing `CMD_UNLINK`, and clean RX thread exit on socket errors or disconnect events.
