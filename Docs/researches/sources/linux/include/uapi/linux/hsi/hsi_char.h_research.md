# Research: sources/linux/include/uapi/linux/hsi/hsi_char.h

## Purpose
This header defines the ioctl ABI for generic HSI character devices. It exposes reset, power-management, break signaling, and RX/TX channel configuration operations.

## Important APIs and Data Structures
`HSC_*` ioctl macros are encoded under `HSI_CHAR_MAGIC`. Commands include `HSC_RESET`, `HSC_SET_PM`, `HSC_SEND_BREAK`, `HSC_SET_RX`, `HSC_GET_RX`, `HSC_SET_TX`, and `HSC_GET_TX`. `struct hsc_rx_config` and `struct hsc_tx_config` carry mode, flow, channel, speed, and arbitration-related settings.

## Control Flow
User space opens an HSI char node, configures receive and transmit parameters, enables or disables power management, sends breaks or reset commands, and then performs data I/O according to the configured mode.

## Dependencies
It includes `<linux/types.h>` and relies on ioctl macros available from the inclusion context.

## Integration Points
The definitions integrate with HSI controller character drivers and modem or peripheral software that uses HSI stream/frame modes.

## Risks
RX/TX configuration must match the attached peer and controller capabilities. Incorrect mode, channel, speed, flow, or arbitration settings can stall communication.

## Test and Build Signals
Build signals include HSI char clients compiling against the header. Runtime signals include successful get/set RX and TX config calls, reset/break behavior, PM mode changes, and working data transfer.
