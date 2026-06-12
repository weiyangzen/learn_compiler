# Research: sources/linux/drivers/mfd/qnap-mcu.c

## Purpose

This file is the UART/serdev MFD core for QNAP NAS microcontrollers. It implements the MCU command protocol with XOR checksums, exposes synchronized command helpers, reads firmware version, registers a power-off handler, and creates EEPROM, input, LED, and hwmon child devices.

## Important APIs/Data Structures

- `struct qnap_mcu_reply` tracks expected reply buffer, length including checksum, received byte count, and completion.
- `struct qnap_mcu` stores the serdev device, bus mutex, active reply, variant data, and firmware version bytes.
- `qnap_mcu_exec()` is the exported command path for children that need a reply payload.
- `qnap_mcu_exec_with_ack()` is the exported command path for commands expected to return `@0`.
- `struct qnap_mcu_variant` instances define baud rate, drive count, fan PWM range, and USB LED availability for TS-133/TS-233/TS-433.

## Control Flow

- `qnap_mcu_probe()` allocates state, selects variant data from OF match, initializes mutex/completion, opens serdev, applies baud/flow/parity settings, reads MCU version, registers a power-off prepare handler, attaches variant platform data to each child cell, and adds child devices.
- `qnap_mcu_exec()` validates reply size, locks the bus, prepares the active reply, writes command bytes plus XOR checksum, waits for transmission and reply completion, verifies reply checksum, rejects controller error replies, and copies payload to the caller.
- `qnap_mcu_receive_buf()` appends incoming bytes into the active reply until the expected length is reached, or completes early if a valid generic/checksum error frame is received.
- `qnap_mcu_power_off()` sends the controller shutdown command during system power-off preparation.

## Dependencies

- Depends on serdev, completions, mutexes, MFD core, reboot sys-off handlers, OF match data, and QNAP MCU public definitions from `<linux/mfd/qnap-mcu.h>`.
- Child devices are platform MFD cells named `qnap-mcu-eeprom`, `qnap-mcu-input`, `qnap-mcu-leds`, and `qnap-mcu-hwmon`.
- Uses devm serdev open and devm MFD/sys-off registration for lifetime management.

## Integration Points

- Child drivers call the exported command helpers against the parent MCU object.
- Variant data is copied into each child cell's platform data before child registration.
- The serdev receive callback is the only path that completes a pending command.
- System power-off goes through the MCU rather than only the PMIC so peripherals are actually powered down.

## Risks

- The receive path assumes only one active reply, protected by `bus_lock`; unsolicited data is consumed with a warning.
- Error replies are shorter than normal replies, so the receive path must detect them before the expected full length arrives.
- `qnap_mcu_exec()` copies exactly the caller-requested payload size even when an error reply completed with fewer bytes; checksum/error checks prevent normal use of that path but the sequencing is tight.
- Static `qnap_mcu_cells[]` is modified at probe time, so multiple MCU instances would share the last assigned platform data.
- Protocol limits are fixed by buffer sizes; newly discovered longer commands or replies require size updates.

## Test/Build Signals

- Build signal: exported `qnap_mcu_exec()` and `qnap_mcu_exec_with_ack()` must link for child drivers.
- Probe signal: valid hardware should respond to `%V` and then register all four child devices.
- Protocol signal: bad reply checksum returns `-EPROTO`; missing reply returns `-ETIMEDOUT`; controller `@8` or `@9` replies are logged and rejected.
- Poweroff signal: system power-off preparation should send `@C0` and require an ACK.
