# Research: sources/linux/drivers/media/cec/usb/pulse8/pulse8-cec.c

## Purpose
This file implements the Pulse-Eight HDMI CEC USB/serial adapter driver over serio. It translates framed Pulse-Eight serial protocol messages into Linux CEC adapter operations, supports optional persistent configuration, and manages autonomous adapter mode.

## Important APIs/Data Structures
`struct pulse8` contains the serio device, CEC adapter, firmware version, ping delayed work, RX queue, TX work state, command completion buffers, serial frame parser state, mutex, and configuration flags. The adapter callbacks are `pulse8_cec_adap_enable`, `pulse8_cec_adap_log_addr`, `pulse8_cec_adap_transmit`, and `pulse8_cec_adap_free`. Protocol opcodes are enumerated in `enum pulse8_msgcodes`.

## Control Flow
Connect allocates state and adapter, opens serio, queries firmware/configuration, registers the adapter, optionally restores persistent config, and schedules periodic EEPROM pings. Serial interrupt handling parses escaped frames, queues received CEC messages, completes command replies, and schedules work for TX/RX completion. TX work sends idletime, ACK polarity, and byte-by-byte transmit commands. Logical address setup writes ACK masks, autonomous mode, device type, logical-address masks, physical address, HDMI version, and OSD name.

## Dependencies
It depends on serio protocol `SERIO_PULSE8_CEC`, CEC core APIs, completions, workqueues, delayed work, mutexes/spinlocks, and module parameters for debug and persistent config.

## Integration Points
It registers a serio driver named `pulse8-cec` and a one-address CEC adapter with physical-address and monitor-all capabilities. It can read/write persistent adapter settings through the device firmware.

## Risks
The byte-stuffing parser and fixed queues must handle malformed serial input and overflow. Command waits time out after one second. Broadcast NACKs are ignored as spurious. EEPROM writes depend on periodic ping work and persistent_config; disconnect must cancel all work before adapter teardown.

## Test/Build Signals
Build requires `CONFIG_USB_PULSE8_CEC`. Runtime signals include firmware version/build-date logs, successful command accepted replies, `cec-ctl` logical address setup, TX completion statuses, RX queue delivery, and periodic EEPROM ping without warnings.
