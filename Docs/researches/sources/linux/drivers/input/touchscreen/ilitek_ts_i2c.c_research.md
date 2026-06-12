# Research: sources/linux/drivers/input/touchscreen/ilitek_ts_i2c.c

## Purpose
`ilitek_ts_i2c.c` is an I2C driver for ILITEK 23xx, 25xx, and Lego-series touchscreen ICs. It initializes the controller protocol, reads panel/firmware metadata, reports multitouch packets, and exposes firmware/product identity through sysfs.

## Important APIs/Data Structures
`struct ilitek_ts_data` stores client, reset GPIO, input device, properties, protocol callback map, protocol version, product/firmware metadata, reset timing, screen bounds, and max touch count. `struct ilitek_protocol_map` maps command indices to command bytes and handlers. Important functions are `ilitek_ts_i2c_probe()`, `ilitek_i2c_write_and_read()`, `ilitek_protocol_init()`, `ilitek_read_tp_info()`, `ilitek_process_and_report_v6()`, and PM hooks.

## Control Flow
Probe validates I2C, allocates state, gets optional reset GPIO, resets, initializes protocol by reading protocol version and rejecting unsupported bootloader/protocol versions, reads MCU/FW/screen/touch/mode info, initializes MT input with firmware-provided bounds and max points, then requests threaded IRQ. IRQ reads one or more 64-byte reports, validates report ID and count against `max_tp`, parses 5-byte contact records, bounds-checks X/Y, reports active slots, and syncs. Suspend disables IRQ and may send sleep; resume wakes, resets, and enables IRQ.

## Dependencies
It depends on I2C, optional reset GPIO, ACPI/OF matching, input multitouch, touchscreen property parsing, sysfs attributes, and unaligned helpers.

## Integration Points
The driver name and I2C ID are `ilitek_ts`; OF compatibles cover ILI2130/2131/2132/2316/2322/2323/2326/2520/2521, and ACPI ID `ILTK0001` is supported. Sysfs exposes `firmware_version` and `product_id`.

## Risks
Protocol v3 and older BL v1.6/v1.7 are explicitly rejected. Report handling assumes v6 packet format with max 40 points. Out-of-range coordinates are skipped, which can hide calibration/bounds mismatches. PM wake behavior depends on `device_may_wakeup()`.

## Test/Build Signals
`module_i2c_driver()`, I2C/ACPI/OF tables, and sysfs groups are build signals. Runtime diagnostics include protocol init failures, touch report ID errors, invalid max point counts, invalid positions, and IRQ request failures.
