# Research: sources/linux/drivers/input/touchscreen/iqs5xx.c

## Purpose

This file is an I2C multitouch driver for Azoteq IQS550, IQS572, and IQS525 trackpad/touchscreen controllers. It initializes the controller, exposes multitouch input events, manages suspend/resume state, and provides sysfs firmware loading for vendor-exported configuration images.

## Important APIs/Data Structures

- `struct iqs5xx_private` holds the I2C client, input device, reset GPIO, touchscreen properties, a serialization mutex, device identity, and exported firmware metadata.
- `struct iqs5xx_dev_id_info`, `struct iqs5xx_status`, and `struct iqs5xx_touch_data` describe packed big-endian controller responses.
- `iqs5xx_read_burst()` and `iqs5xx_write_burst()` implement 16-bit-register I2C transfers with retries for the controller communication window.
- Bootloader helpers include `iqs5xx_bl_open()`, `iqs5xx_bl_cmd()`, `iqs5xx_bl_write()`, and `iqs5xx_bl_verify()`.
- Sysfs attributes `fw_file` and `fw_info` are attached through `iqs5xx_groups`.

## Control Flow

Probe allocates private state, obtains an optional reset GPIO, initializes the device through `iqs5xx_dev_init()`, requests the threaded IRQ, and registers the input device if normal firmware is running. Device initialization reads product and firmware metadata, handles old A000 devices by opening the bootloader, configures input axes from controller resolution, acknowledges reset, enables setup/watchdog/ATI bits, enables touchpad event mode, and closes the communication window.

The IRQ handler reads `IQS5XX_SYS_INFO0` status plus all contact records. A reset flag triggers full reinitialization; otherwise each contact slot reports active state from pressure, translated coordinates via `touchscreen_report_pos()`, and `ABS_MT_PRESSURE`, then ends communication by writing `IQS5XX_END_COMM`.

Firmware update starts from a filename written to `fw_file`. The driver parses a nonstandard Intel HEX export directly, writes the program map through the bootloader, checks bootloader CRC, verifies the custom area, resets, reinitializes, and registers the input device if firmware was required before normal operation.

## Dependencies

The driver depends on I2C, GPIO descriptors, firmware loading, sysfs device attributes, input multitouch, touchscreen property parsing, endian/unaligned helpers, and IRQ threading. Device-tree and I2C ID tables provide bindings for `azoteq,iqs550`, `azoteq,iqs572`, and `azoteq,iqs525`.

## Integration Points

Userspace interacts through evdev multitouch events and through `fw_file`/`fw_info` sysfs files. Firmware images must match the vendor export format and the controller memory map. Platform integration must supply the I2C address, IRQ, optional reset GPIO, and optional touchscreen properties if the board wants to override the controller's native resolution.

## Risks

The device has strict communication-window timing, so unsolicited I2C operations can collide with RDY behavior and clock stretching. Firmware parsing intentionally tolerates vendor checksum deviations only in the custom area; a wrong address range or length can abort updates. During firmware updates the interrupt line is disabled under the driver mutex; missing that serialization could race normal IRQ reads. The bootloader path uses an alternate I2C address derived with `IQS5XX_BL_ADDR_MASK`, which must match hardware expectations.

## Test/Build Signals

Build signals are successful compilation with firmware, GPIO, I2C, and input-mt support. Probe should log or expose `fw_info` once normal firmware is running. Runtime testing should cover IRQ-driven slot reporting, reset recovery, open/close suspend state writes, `fw_file` update success/failure paths, and absent/optional reset GPIO behavior.
