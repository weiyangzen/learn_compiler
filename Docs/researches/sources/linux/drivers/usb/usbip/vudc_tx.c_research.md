# Research: sources/linux/drivers/usb/usbip/vudc_tx.c

## Purpose
`vudc_tx.c` implements the USB/IP transmit side for the virtual UDC. It converts completed URBs or unlink results into USB/IP return PDUs and sends them over the attached TCP socket from a dedicated TX kthread.

## Important APIs/data structures
The file builds `struct usbip_header` responses with `setup_base_pdu()`, `setup_ret_submit_pdu()`, and `setup_ret_unlink_pdu()`. `struct tx_item` wraps either a `struct urbp` submit completion or `struct v_unlink` unlink completion. `v_send_ret_submit()` builds a `kvec` array containing the PDU header, optional IN transfer data, and optional ISO descriptors; `v_send_ret_unlink()` sends only the unlink response header.

## Control flow
`v_tx_loop()` repeatedly drains the TX queue with `v_send_ret()` until a stop request or USB/IP event occurs, then waits on `udc->tx_waitq` when the queue is empty. `v_send_ret()` removes each queued item under `lock_tx`, releases the lock for socket send, dispatches by item type, frees the wrapper, and returns on send failure. Enqueue helpers allocate TX items under atomic context and append submit or unlink responses to `udc->tx_queue`.

## Dependencies
This file depends on USB/IP PDU packing and endian conversion helpers, kernel socket `kernel_sendmsg()`, scatter/gather `kvec`, Linux kthread and waitqueue APIs, and allocation helpers declared in `vudc.h`.

## Integration points
`vudc_transfer.c` queues submit completions and unlink completions after timer processing. `vudc_rx.c` queues immediate unlink responses when an unlink target has already completed. `vudc_sysfs.c` creates and wakes the TX thread after a USB/IP socket is attached.

## Risks
The submit sender must keep `actual_length`, transfer buffer presence, direction, and ISO descriptor lengths consistent; mismatches trigger TCP error events. Allocation failures in enqueue helpers only record events, so callers must tolerate missing responses under memory pressure. Socket short writes are converted to `-EPIPE` and drive disconnect/error behavior.

## Test/build signals
Build signals include correct compilation with USB/IP common functions and socket APIs. Runtime signals include successful `RET_SUBMIT` headers, IN payload transmission, ISO descriptor transmission for isochronous URBs, `RET_UNLINK` responses, TX queue wakeups, and clean thread exit on USB/IP events.
