# Research: sources/linux/drivers/nfc/port100.c

## Purpose

This file implements the Sony Port-100/RCS380 USB NFC digital driver. It binds supported Sony USB IDs, speaks the Port-100 command frame protocol over bulk URBs, and registers an `nfc_digital_dev` with initiator and target-mode operations for Jewel, MIFARE, Felica, ISO14443 A/B, ISO15693, and NFC-DEP.

## Important APIs/Data Structures

- `struct port100` is the device context: USB interface/device, input and output URBs, command work item, command type, skb head/tailroom, and cancellation state.
- `struct port100_cmd` tracks the single in-flight command, including command code, request/response skbs, status, callback, and callback context.
- `struct port100_frame` and `struct port100_ack_frame` describe the wire framing, including preamble, start/extended frame markers, length checksum, data checksum, and postamble.
- `port100_digital_ops` exposes the NFC digital hooks: RF switching, command abort, initiator configuration/send, target configuration/send, and listen operations.
- RF/protocol tables (`in_rf_settings`, `tg_rf_settings`, `in_protocols`, `tg_protocols`) translate NFC digital technology/framing values into Port-100 protocol settings.

## Control Flow

Probe allocates `struct port100`, discovers bulk endpoints, allocates/fills URBs, queries supported command types, selects command type 1 when available, reads firmware version, allocates the NFC digital device, and registers it. Sending starts in digital callbacks, builds a Port-100 command frame around an skb, submits the OUT URB, then submits an IN URB for ACK. ACK completion switches the IN URB callback to response reception. Response completion validates checksums and command code, then schedules work to run the stored digital callback outside URB context. Synchronous helper commands wrap the same async path with a completion. Abort sends a Port-100 ACK cancel frame and kills the input URB. Disconnect unregisters and frees the digital device, kills/frees URBs, and drops the pending command allocation.

## Dependencies

The driver depends on USB core APIs, the NFC digital stack, sk_buff helpers, workqueues, completions, mutexes, and kernel endian helpers. It consumes NFC digital protocol constants and reports device capabilities through `nfc_digital_allocate_device`.

## Integration Points

The USB device table matches Sony vendor ID with RCS380S/RCS380P product IDs. The NFC digital core calls `port100_digital_ops` for polling, listen, transceive, RF on/off, and abort. Debugging integrates through `nfc_dbg`, `nfc_err`, `nfc_info`, and hex dumps of TX/RX frames.

## Risks

The driver assumes one in-flight command; violating that contract returns `-EBUSY` and could otherwise corrupt `dev->cmd`. URB cancellation and command-cancel ACK share `out_urb`, so `out_urb_lock`, `cmd_cancel`, and `cmd_cancel_done` are correctness-critical. Frame validation depends on exact length and checksum handling. Several response paths access first response bytes after transport success, so malformed short device replies can become functional risk if not guarded at each command-specific parser.

## Test/Build Signals

Build coverage comes from compiling the USB driver with NFC digital and USB support. Runtime signals include successful `module_usb_driver(port100_driver)` binding, firmware-version log output, NFC digital device registration, and successful initiator/target transceive callbacks. Negative-path signals include invalid ACK/frame logs, `-ETIMEDOUT` from RF command status, and clean disconnect without pending URB or command leaks.
