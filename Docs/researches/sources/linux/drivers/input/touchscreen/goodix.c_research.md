# Research: sources/linux/drivers/input/touchscreen/goodix.c

## Purpose
`goodix.c` is the main I2C input driver for classic Goodix GT1x/GT9x touchscreen controllers. It powers the controller, handles reset and interrupt-line synchronization, identifies the chip, loads or reads configuration, registers multitouch and delayed pen input devices, and reports touch/key/stylus events.

## Important APIs/Data Structures
Key entry points are `goodix_ts_probe()`, `goodix_configure_dev()`, `goodix_ts_irq_handler()`, `goodix_process_events()`, `goodix_suspend()`, and `goodix_resume()`. Exported helpers shared with firmware upload code are `goodix_i2c_read()`, `goodix_i2c_write()`, `goodix_i2c_write_u8()`, `goodix_send_cfg()`, `goodix_int_sync()`, and `goodix_reset_no_int_sync()`. Static chip descriptors choose config address, config length, and 8-bit or 16-bit checksum behavior. DMI quirk tables select 9-byte reports or inverted X coordinates.

## Control Flow
Probe allocates `struct goodix_ts_data`, obtains regulators/GPIOs, enables power, optionally resets, verifies I2C, checks firmware-upload needs, reads chip ID/version, chooses chip data, and either asynchronously loads a config blob or configures immediately. Event flow reads `GOODIX_READ_COOR_ADDR`, waits for the ready bit, parses touch count, handles firmware requests when needed, reports pen data specially, reports capacitive keys, reports multitouch slots, then clears the coordinate status byte. Suspend frees IRQ when the IRQ pin must become an output, saves backup reference data, and sends screen-off. Resume wakes through the interrupt line, re-syncs, and reloads config if the controller lost it.

## Dependencies
The file depends on I2C, input multitouch, touchscreen property parsing, regulators, GPIO descriptors, ACPI/DMI quirks, firmware loading, IRQ threading, and helpers declared in `goodix.h`.

## Integration Points
It registers an `i2c_driver` named `Goodix-TS` with I2C, ACPI, and OF match tables. It integrates with `goodix_fwupload.c` through firmware-check/request/backup-reference helpers and with userspace through input devices plus optional firmware/config file names.

## Risks
GPIO and ACPI mapping logic is complex and platform-specific. Interrupt-pin reuse during reset/suspend can regress boards with incomplete descriptors. Config checksum/version handling must match the chip family. The code tolerates spurious finger-up interrupts, but malformed touch counts return protocol errors. Firmware-request handling in the input path means upload devices can fail in ways that look like input timeouts.

## Test/Build Signals
Build signals are the `module_i2c_driver()` registration, match tables, and exported helper use. Runtime signals include logs for chip ID/version, I2C failures, invalid config, IRQ request failure, and config-version mismatch on resume.
