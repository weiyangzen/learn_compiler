# Research: sources/linux/drivers/greybus/gb-beagleplay.c

## Purpose

This file implements a Greybus transport for BeaglePlay over a CC1352P7 serial device. It frames Greybus messages using HDLC over `serdev`, starts and stops the remote SVC, and provides firmware-upload support for reflashing the CC1352 bootloader image.

## Important APIs/Data Structures

- `struct gb_beagleplay` holds serdev state, the Greybus host device, HDLC TX/RX buffers and locks, firmware-upload state, GPIOs, completions, and bootloader CRC state.
- `struct hdlc_payload` lets a frame be built from multiple buffers without copying first.
- `struct hdlc_greybus_frame` describes received Greybus HDLC payloads: little-endian CPort, Greybus operation header, and payload.
- `cc1352_bootloader_*` structs and enums encode serial bootloader commands, statuses, download records, and CRC32 requests.
- `gb_hdlc_driver` is the Greybus host callback table for HDLC message send/cancel.

## Control Flow

Probe allocates `gb_beagleplay`, opens and configures the serial device, initializes HDLC state, registers firmware upload support, creates/adds the Greybus host device, and sends a control frame to start the SVC.

Normal receive uses `gb_tty_receive()`. If `flashing_mode` is false, bytes are decoded by `hdlc_rx()`, checked for CRC in `hdlc_rx_frame()`, ACKed when they are HDLC I-frames, and routed by address. Greybus-addressed frames call `greybus_data_rcvd()` with the embedded operation header.

Outgoing Greybus messages enter `gb_message_send()`, which builds an HDLC frame containing CPort, Greybus header, and payload. It enqueues a complete escaped frame into a circular TX buffer under producer locking, schedules TX work, and immediately calls `greybus_message_sent()` after enqueue success.

Firmware upload switches the device into bootloader mode in `cc1352_prepare()`: Greybus is deinitialized, SVC stop is sent best-effort, GPIO reset/backdoor sequencing enters the bootloader, sync and CRC checks run, and erase starts when needed. `cc1352_write()` sends download/data packets, and `cc1352_poll_complete()` verifies CRC, resets, recreates Greybus, and restarts SVC.

## Dependencies

The file depends on serdev, GPIO descriptors, firmware-upload infrastructure, CRC32, CRC-CCITT, circular-buffer helpers, completions, workqueues, and Greybus host APIs. It uses device-tree matching for compatible `ti,cc1352p7`.

## Integration Points

The Greybus operation layer integrates through `gb_hd_create()`, `gb_hd_add()`, `gb_hd_del()`, `greybus_data_rcvd()`, and `greybus_message_sent()`. Userspace firmware flashing integrates through the kernel firmware upload class with device name `cc1352p7`. Remote SVC control is sent as HDLC frames to `ADDRESS_CONTROL`.

## Risks

The same serial stream carries HDLC Greybus traffic and bootloader packets, so `flashing_mode` transitions must avoid mixing parsers. `gb_message_send()` reports send completion when data is queued locally, not when the peer receives it. The TX circular buffer must enqueue whole frames atomically; buffer-full handling drops frames with `-EAGAIN`. Firmware flashing temporarily tears down the Greybus host, so failures during prepare or completion can leave the remote service stopped or Greybus unavailable until recovery.

## Test/Build Signals

Build signals include serdev driver registration, firmware-upload ops compatibility, and GPIO descriptor names resolving. Runtime signals include binding to `ti,cc1352p7`, `greybusN` host creation, successful SVC start frames, HDLC CRC validation, and Greybus traffic reaching `greybus_data_rcvd()`. Firmware-upload tests should exercise same-image skip, erase/write/CRC success, cancel, and failed reinitialization after flashing.
