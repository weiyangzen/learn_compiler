# Research: sources/linux/drivers/input/touchscreen/wdt87xx_i2c.c

## Purpose
This file implements the Weida HiTech WDT87xx I2C touchscreen driver. It supports multitouch input reporting, controller parameter discovery, suspend/resume commands, and sysfs-triggered firmware/configuration updates using RIFF-style firmware chunks.

## Important APIs/Data Structures
- `struct wdt87xx_sys_param` stores firmware/platform ids, physical dimensions, scaling factor, logical maximums, and USB-style vendor/product ids.
- `struct wdt87xx_data` stores the I2C client, input device, firmware-update mutex, cached parameters, and physical path.
- Low-level helpers `wdt87xx_i2c_xfer()`, `wdt87xx_get_desc()`, `wdt87xx_get_string()`, `wdt87xx_get_feature()`, and `wdt87xx_set_feature()` implement the controller command protocol.
- Firmware helpers validate RIFF/WHIF headers, find chunks, erase/write pages, compute MISR checksums, and reset the controller.
- `wdt87xx_ts_interrupt()` reads raw touch packets and `wdt87xx_report_contact()` reports multitouch slots.

## Control Flow
Probe checks plain I2C support, allocates state, reads system parameters, creates and registers a multitouch input device, then requests a threaded IRQ. IRQ handling reads a V1 raw packet, iterates up to ten contacts, filters inactive or out-of-range coordinates, reports active slots, syncs the frame, and returns. Sysfs writes request firmware, validate it, disable IRQ under a mutex, program the selected chunk, reset, and refresh parameters.

## Dependencies
The driver depends on I2C, ACPI matching, firmware loading, unaligned helpers, input multitouch, threaded IRQs, and sysfs attribute groups. It expects firmware files `wdt87xx_fw.bin` and `wdt87xx_cfg.bin` for updates.

## Integration Points
It binds to I2C id `wdt87xx_i2c` and ACPI id `WDHT0001`. Sysfs exposes `config_csum`, `fw_version`, `plat_id`, `update_config`, and `update_fw`. The input device uses discovered vendor/product ids and physical dimensions to set axis ranges and resolution.

## Risks
Firmware update is invasive: it stops reporting, unlocks flash, erases pages, writes aligned data, verifies checksums, and must restart reporting. Any bad firmware chunk or interrupted update can leave the controller needing recovery. IRQ handling assumes the V1 packet layout and ignores older constants defined for earlier packet sizes.

## Test/Build Signals
Build with I2C, ACPI, firmware loader, and input MT support. Runtime signals include successful descriptor/string reads, valid sysfs version values, touch reports across multiple slots, suspend stop/start commands, and firmware-update paths rejecting malformed images before flash writes.
