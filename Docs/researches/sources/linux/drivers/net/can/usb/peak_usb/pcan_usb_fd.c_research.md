# Research: sources/linux/drivers/net/can/usb/peak_usb/pcan_usb_fd.c

## Purpose
Implements the PEAK PCAN-USB FD family backend for the shared `peak_usb` core. It supports PCAN-USB FD, PCAN-Chip USB, PCAN-USB Pro FD, and PCAN-USB X6 descriptors, translating uCAN/PUCAN command and message records into SocketCAN CAN FD, classic CAN, bus state, error counters, timestamps, LEDs, and channel-ID operations.

## Important APIs/data structures
The file exports four `struct peak_usb_adapter` descriptors: `pcan_usb_fd`, `pcan_usb_chip`, `pcan_usb_pro_fd`, and `pcan_usb_x6`. Shared per-interface state is `struct pcan_usb_fd_if`, holding channel devices, firmware information, timestamp reference, calibration-message ignore count, and open count. Per-channel state is `struct pcan_usb_fd_device`, embedding `peak_usb_device`, cached bus error counters, a shared interface pointer, and shared command buffer.

Important packed records include `pcan_ufd_fw_info`, `pcan_ufd_clock`, `pcan_ufd_led`, `pcan_ufd_options`, `pcan_ufd_ts_msg`, `pcan_ufd_ovr_msg`, and `pcan_ufd_device_id`. It also uses PUCAN command/message structures from `linux/can/dev/peak_canfd.h`.

## Control flow
Probe accepts only interface zero for the FD family. Init on the first sibling allocates shared interface state and a 512-byte command buffer, reads firmware info through the Pro vendor-request helper, detects ISO/non-ISO CAN FD support, fills default command endpoints when firmware lacks extended endpoint info, and tells the adapter the driver is loaded. Later siblings reuse the shared state and copy control-mode capabilities. Init also optionally replaces data endpoint addresses from firmware, selects the configured clock domain, and restores LED default.

Start programs all standard-ID filter rows to accept all frames, enables error and calibration messages on the first opened channel, clears cached error counters, and then the common core turns the bus on. Bus-on builds a command list that resets error counters, sets ISO/non-ISO behavior when supported, and enters normal or listen-only mode. RX decoding walks aligned PUCAN records until a null-size terminator, dispatching CAN/CAN FD frames, calibration timestamps, error-counter records, status records, and overrun records. TX encoding builds a `PUCAN_MSG_CAN_TX` record with classic or FD DLC, BRS, ESI, RTR, extended-ID, and single-shot flags, followed by a null terminator.

## Dependencies
It depends on the shared PEAK core, Pro vendor request definitions from `pcan_usb_pro.h`, Linux USB bulk/control transfers, SocketCAN CAN FD helpers, and the PEAK CAN FD PUCAN structures/macros in `linux/can/dev/peak_canfd.h`.

## Integration points
The common core dispatches all netdev operations through the exported adapter descriptors. FD-family adapters share endpoint conventions with Pro hardware unless firmware provides extended endpoint numbers. Ettool uses shared timestamp and EEPROM handlers plus the FD LED `set_phys_id()` implementation. Bus error counters are exposed through `pcan_usb_fd_get_berr_counter()`.

## Risks
Command buffers are shared by sibling channels and synchronous command paths, so concurrent operations must respect the core's call contexts. Full-speed devices require command splitting into 64-byte packets, making command-list termination important. Firmware version determines CAN FD ISO/non-ISO behavior and endpoint layout; wrong detection can break data paths. RX record-size validation protects against fragmented records, but malformed size/type fields can drop a whole USB packet. Channel indexes from messages are checked only against the two-slot array.

## Test/build signals
Build signals include successful compilation against `peak_canfd.h` PUCAN macros and all four adapter descriptors resolving in the PEAK core table. Runtime signals include firmware version logs, warnings for incompatible clock frequencies, endpoint override behavior on extended firmware info, CAN FD traffic with BRS/ESI, non-ISO mode toggling, overrun error frames, bus-off restart, ethtool LED blinking, EEPROM channel-ID access, and packet dumps on malformed RX records.
