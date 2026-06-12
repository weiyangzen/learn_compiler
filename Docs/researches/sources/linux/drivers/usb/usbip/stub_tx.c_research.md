# Research: sources/linux/drivers/usb/usbip/stub_tx.c

## Purpose
This file implements the USB/IP host-driver transmit path. It converts completed physical-device URBs and unlink completions into USB/IP response PDUs and sends them to the remote VHCI client.

## Important APIs and Data Structures
Public functions are `stub_enqueue_ret_unlink()`, `stub_complete()`, and `stub_tx_loop()`. Internal helpers build `USBIP_RET_SUBMIT` and `USBIP_RET_UNLINK` headers, dequeue `stub_priv` and `stub_unlink` entries, and send transfer/iso data with `kernel_sendmsg()`. It operates on `priv_tx`, `priv_free`, `unlink_tx`, and `unlink_free` lists.

## Control Flow
Physical URB completion calls `stub_complete()`, which records status, waits for all split-SG URBs when needed, and either queues a submit response or an unlink response. The TX thread prioritizes submit responses, then unlink responses, then sleeps on `tx_waitq`. Submit responses include the USB/IP header, IN transfer data or reassembled split-SG data, and isochronous descriptors. After sending, completed private records and unlink records are freed.

## Dependencies
The file depends on USB core completion semantics, kernel sockets, kvec sendmsg, scatterlist iteration, common USB/IP packing/endian helpers, iso descriptor helpers, and list locking from `struct stub_device`.

## Integration Points
`stub_rx.c` submits URBs and marks unlinking state; `stub_main.c` provides private-object cleanup; `stub_dev.c` owns the socket and thread lifecycle. Responses are consumed by `vhci_rx.c` on the client side.

## Risks
TX ordering is deliberate: submit responses are sent before unlink responses to match the documented late-unlink behavior. Split-SG reassembly must report aggregate `actual_length` and first error status correctly. Socket send failures schedule TCP error events. `stub_enqueue_ret_unlink()` uses a VDEV malloc event constant in this source snapshot, which is suspicious for host-side error reporting.

## Test and Build Signals
Build signals include successful linkage with common USB/IP helpers and `stub_complete()` references. Runtime signals include TX wakeups after URB completion, correct RET_SUBMIT payload sizes for IN, SG, and iso transfers, RET_UNLINK replies, freeing of `priv_free`/`unlink_free`, and connection shutdown on send failures.
