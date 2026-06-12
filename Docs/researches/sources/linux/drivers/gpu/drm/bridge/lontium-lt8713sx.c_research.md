# Research: sources/linux/drivers/gpu/drm/bridge/lontium-lt8713sx.c

## Purpose
This file implements an I2C DRM bridge driver for the Lontium LT8713SX. The display path is represented as a simple pass-through DRM bridge to a downstream DisplayPort bridge/connector, while most of the file is dedicated to an in-field firmware update path for `lt8713sx_fw.bin`.

## Important APIs/Data Structures
- `struct lt8713sx` contains the DRM bridge, downstream bridge pointer, 16-bit paged regmap, OCM access mutex, reset/enable GPIOs, I2C client, firmware pointer, staging buffer, CRC values, and firmware bank count.
- `lt8713sx_regmap_config` exposes a 0x0000-0xffff address space through page register `0xff`, with no regcache.
- `lt8713sx_bridge_funcs` only implements `.attach`.
- Sysfs exposes write-only `lt8713sx_firmware`, which triggers `lt8713sx_firmware_update()`.
- Firmware metadata is declared through `MODULE_FIRMWARE("lt8713sx_fw.bin")`.

## Control Flow
Probe checks I2C functionality, allocates state, initializes `ocm_lock`, creates regmap, finds the downstream bridge on DT port 1, initializes reset/enable GPIOs, enables `vdd` then `vcc`, resets the chip, registers a DisplayPort-type DRM bridge, and populates the CRC8 table.

The attach callback forwards the encoder to the downstream bridge. The firmware sysfs store path locks OCM access, enables I2C access to the on-chip MCU region, requests firmware, stages up to 256 KiB in a 0xff-filled buffer, computes a main CRC and per-12 KiB bank CRCs, erases flash blocks, writes data through SRAM pages, validates main and bank CRCs by loading flash back to SRAM, disables I2C MCU access, resets on success, and releases all temporary firmware memory.

## Dependencies
- Kernel subsystems: I2C, regmap, firmware loader, CRC8, GPIO, regulator, mutex, sysfs attributes, and DRM bridge.
- Device tree must provide output graph port 1 for `drm_of_find_panel_or_bridge()`.
- Supplies are named `vdd` and `vcc`; GPIOs are `reset` and optional `enable`.
- Kconfig builds this as `CONFIG_DRM_LONTIUM_LT8713SX`; Makefile output is `lontium-lt8713sx.o`.

## Integration Points
- DRM integration is minimal: the driver contributes a DisplayPort bridge and delegates attach to `next_bridge`.
- Firmware update is an operator-triggered sysfs interface rather than automatic bridge bring-up logic.
- The OCM mutex is the integration boundary between firmware programming and any register access that must stop or coordinate with the chip's MCU.

## Risks
- Firmware update writes flash and erases eight 32 KiB blocks; interrupted writes can leave the bridge unusable until recovery firmware is loaded.
- `bank_crc_value` has 17 slots, but firmware size and bank count assumptions should stay aligned with the 256 KiB staging layout.
- Many register writes ignore return codes, so low-level I2C failures during erase/write/CRC checks may be reported only indirectly.
- The sysfs store ignores input content; any write attempts a firmware update.
- Display-side validation is delegated entirely to the downstream bridge; this driver has no mode validation or HPD/EDID hooks.

## Test/Build Signals
- Build with `CONFIG_DRM_LONTIUM_LT8713SX`, firmware loader, I2C, regmap, DRM bridge, and regulator/GPIO support.
- Probe should fail cleanly on missing I2C functionality, missing downstream bridge, missing reset GPIO, or unavailable supplies.
- Firmware testing should cover valid image, oversized image, short image, absent firmware file, CRC mismatch logs, repeated sysfs writes, and recovery after reset.
