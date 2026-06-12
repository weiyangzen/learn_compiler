# Research: sources/linux/drivers/usb/usbip/stub_rx.c

## Purpose
This file implements the USB/IP host-driver receive path. It receives USB/IP commands from the client, reconstructs local URBs for the physical USB device, handles unlink requests, and submits work to the USB core.

## Important APIs and Data Structures
Key routines include `stub_rx_loop()`, `stub_rx_pdu()`, `stub_recv_cmd_submit()`, `stub_recv_cmd_unlink()`, `stub_priv_alloc()`, `get_pipe()`, `masking_bogus_flags()`, and special-control-request tweak helpers. It uses `struct stub_device`, `struct stub_priv`, `struct usbip_header`, SG lists, and URBs.

## Control Flow
The RX thread repeatedly receives a fixed USB/IP header, converts endian fields, validates the device ID/status, and dispatches by command. Submit handling allocates `stub_priv`, maps the requested endpoint to a pipe, allocates transfer buffers or SG tables, builds one or more URBs, unpacks USB/IP fields into URBs, receives OUT payload and isochronous descriptors, optionally performs local special requests, and submits URBs. Unlink handling searches pending `priv_init` entries, marks matching URBs as unlinking, updates the sequence number to the unlink sequence, and calls `usb_unlink_urb()`.

## Dependencies
The file depends on USB core URB submission/unlink APIs, endpoint helpers, HCD SG limits, scatterlist allocation, common USB/IP receive/packing helpers, and stub TX completion behavior.

## Integration Points
Submitted URBs complete through `stub_complete()` in `stub_tx.c`. Received payloads and iso descriptors are parsed by `usbip_common.c`. Allocation and cleanup rely on `stub_priv_cache` and cleanup helpers in `stub_main.c`.

## Risks
Wire data controls transfer lengths, endpoint selection, flags, and iso packet counts; validation must stay strict. SG fallback splits one logical request into multiple URBs, complicating completion and cleanup. Special control requests execute local USB core operations instead of normal URB submission. The source snapshot contains a duplicated `return usb_rcvctrlpipe()` line, a compile/readability risk.

## Test and Build Signals
Build requires USB HCD, scatterlist, and USB/IP common helpers. Runtime signals include successful receipt of `USBIP_CMD_SUBMIT` and `USBIP_CMD_UNLINK`, physical URB submission, clean handling of invalid endpoints or TCP errors, and correct unlink replies for pending and already-completed URBs.
