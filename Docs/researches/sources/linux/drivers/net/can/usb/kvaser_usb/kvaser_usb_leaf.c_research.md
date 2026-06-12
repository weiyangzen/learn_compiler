# Research: sources/linux/drivers/net/can/usb/kvaser_usb/kvaser_usb_leaf.c

## Purpose
`kvaser_usb_leaf.c` implements the Kvaser Leaf and UsbcanII protocol backend for the common Kvaser USB driver. It supports classic CAN command formats, software/card/capability discovery, bitrate programming, timestamp conversion, TX ACK handling, RX frame decoding, Leaf/UsbcanII error event handling, LED control, chip lifecycle, and endpoint setup.

## Important APIs and Data Structures
The file defines command IDs and message flags for Leaf and UsbcanII firmware, packed command payloads for card/software info, busparams, LED action, TX/RX CAN, chip state, TX ACK, CAN error, generic error, clock overflow, ctrlmode, flush queue, log messages, and capability commands. `struct kvaser_cmd` is the common command envelope with family-specific union members.

`kvaser_usb_leaf_cmd_sizes_leaf[]` and `kvaser_usb_leaf_cmd_sizes_usbcan[]` describe minimum command sizes for validation. `struct kvaser_usb_err_summary` normalizes family-specific error events. `struct kvaser_usb_net_leaf_priv` stores the back-pointer to common net private data, delayed chip-state polling work, and startup bus-join state. The backend exports `kvaser_usb_leaf_dev_ops`.

## Control Flow
Probe through the common core asks this backend to find bulk endpoints, initialize common card ctrlmodes, read software info with retry for first-command timeouts, read card info, and optionally discover Leaf extended capabilities. Software info selects a device config based on family, firmware clock options, and quirks; card info fills channel count, EAN, serial, and hardware revision.

TX conversion builds `CMD_TX_STD_MESSAGE` or `CMD_TX_EXT_MESSAGE` from a SocketCAN classic CAN SKB, encodes standard/extended IDs into firmware byte layout, records DLC, payload, RTR flag, channel, and transaction id. TX ACK processing validates the channel, resolves the echo context from TID, stamps the echo SKB using Leaf 48-bit or Usbcan timestamp conversion, accounts TX stats, releases the context, and wakes the queue.

RX bulk parsing walks variable-length commands and handles zero-length alignment placeholders at USB max-packet boundaries. Command dispatch routes start/stop replies to completions, RX standard/extended/log messages to SKB allocation, chip state and CAN error events to family-specific error normalization, TX ACKs to echo completion, busparams replies to readback completion, and Usbcan clock overflow events to timestamp high bits.

Start and stop commands use completions and delayed work. Leaf error handling polls chip state after error/passive conditions because improved state is not always reported automatically. Bus-off, restart, carrier, and error SKB behavior is translated into SocketCAN state changes and counters.

## Dependencies
This backend depends on the common Kvaser USB helpers for synchronous/asynchronous USB commands, TX URB unlinking, overflow error creation, shared device state, and netdevice lifecycle. It depends on SocketCAN classic CAN helpers, CAN error frames, CAN state transitions, delayed work, completions, USB endpoint descriptors, and timestamp helpers from `kvaser_usb.h`.

## Integration Points
`kvaser_usb_leaf_dev_ops` is consumed by the common core for Leaf and UsbcanII product IDs. The core maps product quirks and family values into this backend. Devlink metadata is populated by this backend through software/card info fields. SocketCAN integration includes ctrlmode support for triple-sampling, listen-only when available, error reporting, bus error counters, classic CAN echo, and hardware timestamping.

## Risks
The backend handles two related but different command layouts; size validation and family checks are critical. Usbcan timestamps require tracking overflow events, so missed `CMD_USBCAN_CLOCK_OVERFLOW_EVENT` messages can skew timestamps. Some firmware can emit stale bus-off state during startup, handled by `joining_bus`; changes around startup state can reintroduce false bus-off reports. RX parsing must respect zero-length alignment placeholders or high-load traffic can lose events. CAN FD is intentionally not supported in this backend; common core optional callbacks must remain null-safe.

## Test and Build Signals
Build signals include successful linkage of `kvaser_usb_leaf_dev_ops` and no warnings from the packed command layouts. Runtime signals include successful probe of Leaf and UsbcanII devices, correct channel counts, devlink metadata, bitrate set/readback on Leaf, graceful `-EOPNOTSUPP` readback on UsbcanII, RX/TX classic CAN traffic, hardware timestamps, error counter updates, bus-off/restart behavior, delayed chip-state polling during errors, LED identify, and no command-size or format warnings under heavy RX load.
