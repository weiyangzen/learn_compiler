# Research: sources/linux/drivers/input/touchscreen/raydium_i2c_ts.c

## Purpose
`raydium_i2c_ts.c` drives Raydium I2C multitouch controllers such as `rm32380`. It supports normal touch reporting, bootloader recovery state detection, firmware update via sysfs, calibration commands, regulator/reset based power sequencing, and suspend/resume.

## Important APIs/Data Structures
`struct raydium_data` stores the I2C client, input device, regulators, optional reset GPIO, queried firmware/hardware info, report-buffer layout, sysfs mutex, and current boot mode. `struct raydium_info` and `struct raydium_data_info` describe controller geometry, report sizes, data-bank address, and version fields. The custom `raydium_i2c_send()` and `raydium_i2c_read()` helpers perform bank-switch plus data transfer in a single `i2c_transfer()` sequence when addresses exceed one byte. Firmware helpers implement bootloader state checks, page writes, checksum calculation, watchdog disable, boot/firmware triggers, and transition between main and bootloader modes.

## Control Flow
`raydium_i2c_probe()` checks full I2C functionality, allocates state, obtains `avdd` and `vccio`, gets optional reset GPIO, powers on, probes the address with an SMBus byte transfer, initializes the device, allocates a report buffer sized from controller metadata, registers an MT input device, and requests a threaded IRQ. Initialization waits for a boot hello packet, classifies the device as main firmware or bootloader, then queries either main data-bank info or bootloader hardware ID. The IRQ path ignores events outside main firmware mode, reads the report package from the data bank, verifies the firmware CRC against a local checksum, and reports contacts by fixed slots. Sysfs `update_fw` disables IRQ, writes firmware pages through the bootloader, returns to main firmware, reinitializes metadata, and re-enables IRQ.

## Dependencies
The driver depends on I2C raw transfer support, firmware loading, regulator framework, GPIO descriptors, ACPI/OF/I2C device matching, input MT core, and optional system wake IRQ behavior through device wakeup policy. It intentionally avoids regmap because bank switching and the following access must not be split by unrelated I2C traffic on a shared bus.

## Integration Points
It registers as an I2C driver named `raydium_ts` with I2C IDs `raydium_i2c` and `rm32380`, ACPI ID `RAYD0001`, and OF compatible `raydium,rm32380`. Input integration reports ABS_MT position, pressure, and contact major/minor. Sysfs exposes `fw_version`, `hw_version`, `boot_mode`, write-only `update_fw`, and write-only `calibrate`. PM integration sends a sleep command for wake-capable devices or powers regulators off otherwise.

## Risks
The bank-switch protocol is fragile: splitting transactions can corrupt communication, and firmware update relies on several undocumented command sequences and timing delays. Report layout is taken from controller metadata; if `pkg_size` changes after allocation, the driver warns and keeps the old buffer size. Firmware update failures can leave the controller in bootloader recovery mode. Suspend returns `-EBUSY` in bootloader mode, which is intentional but can surprise system suspend tests. CRC mismatches drop touch frames without recovery beyond logging.

## Test/Build Signals
Build with Raydium touchscreen support, firmware loader, regulator, GPIO, ACPI/OF as applicable, and I2C. Runtime tests should verify probe metadata, sysfs version reads, MT events under IRQ load, CRC warning absence during normal use, suspend/resume in both wake and non-wake configurations, and firmware update failure handling with IRQ re-enabled afterward.
