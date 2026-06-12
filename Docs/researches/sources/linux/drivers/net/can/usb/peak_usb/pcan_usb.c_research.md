# Research: sources/linux/drivers/net/can/usb/peak_usb/pcan_usb.c

## Purpose
Implements the classic single-channel PEAK PCAN-USB adapter backend for the shared `peak_usb` core. It translates PCAN-USB command and message records into SocketCAN bit timing, bus state, CAN frame, error-frame, timestamp, channel-ID, and LED operations.

## Important APIs/data structures
The file exports the `pcan_usb` `struct peak_usb_adapter` descriptor consumed by `pcan_usb_core.c`. Private state is `struct pcan_usb`, embedding `struct peak_usb_device`, a `peak_time_ref`, a restart timer, and cached `can_berr_counter` values. `struct pcan_usb_msg_context` tracks a received USB packet while decoding record count, timestamp compression, parse cursor, netdev, and private device.

Important callbacks include `pcan_usb_set_bittiming()`, `pcan_usb_set_bus()`, `pcan_usb_restart_async()`, `pcan_usb_get_can_channel_id()`, `pcan_usb_set_can_channel_id()`, `pcan_usb_decode_buf()`, `pcan_usb_encode_msg()`, `pcan_usb_start()`, `pcan_usb_init()`, and `pcan_usb_get_berr_counter()`.

## Control flow
Probe validates that the interface exposes only the expected command and message endpoints. Init reads the serial number, sets up the restart timer, logs hardware information, and enables one-shot/loopback on sufficiently new firmware. When the netdev starts, `pcan_usb_start()` resets the timestamp reference, clears error counters, enables bus-error reporting, applies listen-only mode when supported, and disables external VCC.

RX enters through the common core, which calls `pcan_usb_decode_buf()`. The decoder walks PCAN-USB records: internal records update timestamps, bus events, and error states; data records allocate CAN skbs, decode standard or extended IDs, RTR state, DLC, payload, and compressed timestamps, then post to `netif_rx()`. TX enters through `pcan_usb_encode_msg()`, which builds one PCAN-USB CAN frame record from the skb, applying extended-ID, RTR, loopback SRR, and one-shot AT flags. Bus-off restart is asynchronous: the core allocates a URB, `pcan_usb_restart_async()` sends the bus-on command, completion arms a short timer, and the timer calls `peak_usb_restart_complete()`.

## Dependencies
It depends on the shared PEAK core declarations in `pcan_usb_core.h`, Linux USB bulk transfers, SocketCAN helpers from `linux/can/dev.h` and `linux/can/error.h`, ethtool physical-ID support, timers, and unaligned little-endian accessors. It relies on the SJA1000-style bit timing encoding used by this adapter firmware.

## Integration points
`pcan_usb_core.c` discovers the adapter through `peak_usb_table`, allocates the containing `struct pcan_usb`, and dispatches netdev operations through the adapter callback table. Ettool EEPROM access is shared with the core, but this backend overrides EEPROM length to one byte because the classic device only supports an 8-bit channel ID. Hardware timestamps are converted through the shared `peak_time_ref` helpers.

## Risks
The receive parser is sensitive to record length and compressed timestamp ordering; malformed records return `-EINVAL` and trigger a packet dump in the core. Channel-ID writes are limited to 8 bits and are rejected while the interface is up because flashing causes a temporary disconnect. Older firmware lacks loopback and one-shot support. Error state changes depend on recently received bus-event error counters, so missing event records can affect warning/passive attribution. Restart requires both the asynchronous USB command and the delayed timer to complete.

## Test/build signals
Build coverage is the `peak_usb` module with the `pcan_usb` descriptor linked into the common USB ID table. Runtime signals include probe rejection on unexpected endpoints, serial and firmware logs from init, BTR register logs during bitrate setup, warnings for bus-error reporting failures, `usb message length error`, `unexpected function`, packet dumps on decode failure, ethtool LED blinking, EEPROM channel-ID get/set, and SocketCAN bus-off/restart behavior.
