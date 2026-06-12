# Research: sources/linux/drivers/media/cec/usb/rainshadow/rainshadow-cec.c

## Purpose
This file implements the RainShadow Tech HDMI CEC adapter driver over serio. It translates the adapter’s ASCII command protocol into Linux CEC adapter operations and parses received/status lines from the serial stream.

## Important APIs/Data Structures
`struct rain` stores the serio device, CEC adapter, command completion, work item, low-level ring buffer, current command parser state, command reply buffer, and write mutex. Adapter callbacks are `rain_cec_adap_enable`, `rain_cec_adap_log_addr`, and `rain_cec_adap_transmit`. `rain_process_msg` converts `REC` and `STA` protocol lines to CEC RX and TX completion events.

## Control Flow
Connect allocates state and adapter, opens serio, runs setup commands for firmware/config/address, registers the CEC adapter, and updates the device pointer. The interrupt handler pushes bytes into a 256-byte ring buffer and schedules work. Work parses command lines starting with `?` and ending in carriage return, dispatching CEC receive/status lines or completing setup replies. Transmit formats CEC bytes as ASCII hex commands and sends them under `write_lock`.

## Dependencies
It depends on serio protocol `SERIO_RAINSHADOW_CEC`, CEC core APIs, workqueues, completions, spinlocks, mutexes, hex helpers, and ctype parsing.

## Integration Points
It registers a serio driver named `rainshadow-cec` and a one-address CEC adapter with physical-address and monitor-all capabilities. The local Kconfig/Makefile select and build it.

## Risks
The parser accepts serial text and must handle garbage, ring-buffer overflow, incomplete commands, and timeouts. Higher-level protocol support is explicitly disabled in comments. TX completion depends on later status lines rather than synchronous command acknowledgment.

## Test/Build Signals
Build requires `CONFIG_USB_RAINSHADOW_CEC`. Runtime signals include firmware version log, successful setup command replies (`REV`, `QTY`, `CFG`, `ADR`), CEC RX from `REC` lines, and TX statuses from `STA` lines.
