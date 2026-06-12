# Research: sources/linux/drivers/usb/usbip/vhci_rx.c

## Purpose
This file implements the receive thread for the USB/IP virtual host controller. It receives submit and unlink replies from a remote host driver and completes or gives back the corresponding local URBs.

## Important APIs and Data Structures
The exported helper `pickup_urb_and_free_priv()` finds a pending `vhci_priv` by sequence number, removes it from `priv_rx`, frees it, clears `urb->hcpriv`, and returns the URB. Internal handlers process `USBIP_RET_SUBMIT` and `USBIP_RET_UNLINK` PDUs. It uses `struct vhci_device`, `struct vhci_hcd`, `struct vhci_unlink`, `struct urb`, and `struct usbip_header`.

## Control Flow
The RX loop exits on kthread stop or device events. Each iteration receives a header, handles EOF/TCP errors, endian-converts the PDU, and dispatches by command. Submit replies locate the original URB, unpack status/length fields, receive IN payload and iso descriptors, restore iso padding, unlink the URB from the HCD endpoint, and give it back to USB core. Unlink replies locate the pending unlink, then either give back the target URB with unlink status or ignore the reply if the submit result already completed it.

## Dependencies
The file depends on common USB/IP receive, endian, payload, and iso helpers; USB HCD unlink/giveback APIs; VHCI list locking; kthreads; and optional KCOV remote coverage.

## Integration Points
`vhci_tx.c` moves submitted URBs to `priv_rx` and unlink records to `unlink_rx`. `vhci_hcd.c` queues URBs and handles disconnect cleanup. Remote `stub_tx.c` sends the replies consumed here.

## Risks
A missing sequence number indicates protocol desynchronization and triggers TCP error recovery. Malformed payload or iso metadata sets URB status to `-EPROTO` before giveback. Late unlink races are expected and documented, so callers must tolerate submit completion arriving before unlink completion.

## Test and Build Signals
Build signals include resolution of common helpers and `pickup_urb_and_free_priv()`. Runtime signals include correct URB giveback on RET_SUBMIT, graceful handling of idle timeouts with no pending URBs, RET_UNLINK cleanup, and connection error events on short headers or unknown commands.
