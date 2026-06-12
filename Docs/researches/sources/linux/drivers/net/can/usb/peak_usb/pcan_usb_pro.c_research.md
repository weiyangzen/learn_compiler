# Research: sources/linux/drivers/net/can/usb/peak_usb/pcan_usb_pro.c

## Purpose
Implements the two-channel PEAK PCAN-USB Pro backend for the shared `peak_usb` core. It handles the Pro-specific record protocol for configuration commands, CAN frame TX/RX, timestamp synchronization, error/status frames, LED identification, firmware information, and shared interface state.

## Important APIs/data structures
The file exports the `pcan_usb_pro` `struct peak_usb_adapter`. `struct pcan_usb_pro_interface` is shared by both channels and stores channel device pointers, a shared timestamp reference, calibration-message ignore count, and open count. `struct pcan_usb_pro_device` embeds the common PEAK device, points to the shared interface, and caches the CCBT bit timing value. `struct pcan_usb_pro_msg` is the message builder/parser for command and data records.

Key callbacks are `pcan_usb_pro_init()`, `pcan_usb_pro_exit()`, `pcan_usb_pro_free()`, `pcan_usb_pro_set_bus()`, `pcan_usb_pro_set_bittiming()`, `pcan_usb_pro_get_can_channel_id()`, `pcan_usb_pro_set_can_channel_id()`, `pcan_usb_pro_decode_buf()`, `pcan_usb_pro_encode_msg()`, `pcan_usb_pro_start()`, `pcan_usb_pro_stop()`, and `pcan_usb_pro_restart_async()`. The file also exports `pcan_usb_pro_send_req()` and `pcan_usb_pro_restart_complete()` for FD-family reuse.

## Control flow
Init allocates the shared interface on the first channel, reads firmware and bootloader info via vendor control requests, sends the driver-loaded request, logs hardware/serial information, and stores each channel pointer. Start applies listen-only mode, enables the receive filter, and on the first open initializes timestamps and enables timestamp records. Stop disables timestamp records when the last channel closes.

Command construction uses `pcan_msg_init_empty()` and `pcan_msg_add_rec()` to append typed records before synchronous bulk submission. Responses are read from the command IN endpoint and matched by record type and channel. RX decoding parses the record count, validates each record size, and dispatches CAN records, status records, and timestamp records. CAN records allocate skbs, decode channel, ID, length, RTR and extended flags, timestamp them, update stats, and post to the network stack. Status records synthesize CAN error frames and manage warning, passive, bus-off, and overrun states. TX encoding selects 0-, 4-, or 8-byte record formats and applies extended, RTR, and single-shot flags.

## Dependencies
It depends on `pcan_usb_core.h`, Pro protocol definitions in `pcan_usb_pro.h`, Linux USB control and bulk APIs, SocketCAN core/error helpers, ethtool, and kernel varargs for generic record building.

## Integration points
The common PEAK core owns USB driver registration and netdev lifecycle, while this backend supplies the Pro adapter descriptor and callbacks. `pcan_usb_fd.c` reuses Pro vendor control requests and restart completion. Ettool physical-ID calls drive Pro LED modes, and shared core EEPROM operations call the Pro channel-ID callbacks.

## Risks
The varargs record builder depends on callers passing the exact argument types and lengths for each record ID. Shared interface lifetime is tied to sibling links; incorrect sibling ordering could leak or free shared state too early. Status handling intentionally suppresses repeated state frames, which reduces noise but can hide repeated hardware indications. The driver caches CCBT to reapply before bus-on, so bit timing must be set before activation. Timestamp calibration ignores the first five records to avoid unstable clocks.

## Test/build signals
Build signals include the exported `pcan_usb_pro` descriptor and helper symbols resolving for both Pro and FD-family code. Runtime signals include firmware and bootloader info logs, driver-loaded vendor request success, endpoint validation, receive packet dumps for unsupported or fragmented records, LED identification via ethtool, channel-ID EEPROM access, timestamped RX packets, and SocketCAN error frames for bus-off, warning/passive, and overrun conditions.
