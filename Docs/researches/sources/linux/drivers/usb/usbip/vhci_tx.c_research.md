# Research: sources/linux/drivers/usb/usbip/vhci_tx.c

## Purpose
This file implements the transmit thread for USB/IP VHCI. It serializes local URBs and unlink requests into USB/IP command PDUs and sends them to the remote host-export driver.

## Important APIs and Data Structures
The main API is `vhci_tx_loop()`. Internal helpers create submit and unlink PDUs, dequeue `vhci_priv` entries from `priv_tx` to `priv_rx`, dequeue `vhci_unlink` entries from `unlink_tx` to `unlink_rx`, and send kvec arrays through the TCP socket. It uses URB SG lists, setup packets, and optional isochronous descriptor PDUs.

## Control Flow
The TX loop first drains pending submit URBs, then pending unlink requests, then waits on `waitq_tx`. Submit handling builds a `USBIP_CMD_SUBMIT` header with sequence, remote device ID, direction, endpoint, and packed URB fields; it appends OUT transfer data and iso descriptors when present; then sends the message and leaves the URB pending in `priv_rx`. Unlink handling builds `USBIP_CMD_UNLINK` with a new sequence and the target submit sequence, sends it, and leaves the unlink pending in `unlink_rx`.

## Dependencies
The file depends on kernel socket sendmsg, kthreads, scatterlist iteration, USB endpoint/pipe helpers, and common USB/IP packing, endian, iso descriptor, and event helpers.

## Integration Points
`vhci_hcd.c` queues `vhci_priv` and `vhci_unlink` records and wakes `waitq_tx`. `vhci_rx.c` consumes `priv_rx` and `unlink_rx` after remote replies. Remote `stub_rx.c` consumes the command PDUs sent here.

## Risks
On send failure, queued items may already have moved to RX lists and require event cleanup. SG and iso paths must size kvec arrays correctly. The source snapshot calls `usbip_event_add(&vdev->ud, SDEV_EVENT_ERROR_MALLOC)` in a VHCI malloc path, which is suspicious because VHCI normally uses VDEV events.

## Test and Build Signals
Build signals include linkage with `usbip_alloc_iso_desc_pdu()` and VHCI structures. Runtime signals include CMD_SUBMIT traffic for control/bulk/interrupt/iso URBs, OUT SG payload transmission, CMD_UNLINK traffic after local unlink, TX sleep/wakeup behavior, and VDEV TCP error events on short sends.
