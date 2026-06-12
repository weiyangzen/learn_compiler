# Research: sources/linux/drivers/gpu/drm/panel/panel-olimex-lcd-olinuxino.c

## Purpose
This I2C panel driver supports Olimex LCD-OLinuXino panels whose timing and display metadata are stored in an onboard EEPROM. It exposes a DPI `drm_panel`, powers the panel through a regulator and enable GPIO, and dynamically builds display modes from EEPROM contents.

## Important APIs/Data Structures
`struct lcd_olinuxino_mode` mirrors the serialized timing records. `struct lcd_olinuxino_info` stores name, physical size, bpc, bus format, and bus flag. `struct lcd_olinuxino_eeprom` is the packed 256-byte EEPROM layout with magic, revision, serial, mode count, reserved mode storage, and checksum. `struct lcd_olinuxino` stores the DRM panel, I2C client, mutex, regulator, enable GPIO, and EEPROM cache.

## Control Flow
Probe checks I2C functionality, allocates a DPI panel, reads 256 bytes in SMBus block chunks under a mutex, validates CRC32 and magic, clamps `num_modes` to 4, gets the power regulator and enable GPIO, resolves backlight, and adds the panel. Prepare enables the regulator and enable GPIO. Unprepare clears the enable GPIO and disables the regulator. `get_modes` iterates EEPROM mode records, converts them to `drm_display_mode`, marks the first preferred, and applies EEPROM display info.

## Dependencies
The file depends on I2C SMBus block reads, CRC32, mutexes, regulator and GPIO descriptors, DRM panel/mode APIs, media bus display info, and `drm_panel_of_backlight`.

## Integration Points
The OF compatible is `olimex,lcd-olinuxino`. Display integration is through `DRM_MODE_CONNECTOR_DPI`. EEPROM-provided `bus_format` and `bus_flag` are passed to the connector so the downstream RGB bridge/controller can configure sampling and bus width.

## Risks
The driver trusts the EEPROM layout after checksum validation; corrupt but checksum-valid mode data can still produce unusable timings. The reserved field is cast to timing structs, so packed layout and endian assumptions matter. I2C read failures abort probe, making the EEPROM a hard dependency.

## Test/Build Signals
Build coverage requires I2C, CRC32, DRM panel, regulator, GPIO, and backlight support. Runtime signals are successful 256-byte EEPROM read, checksum and magic match, mode count from 1 to 4, proper DPI bus metadata, and regulator/enable GPIO transitions during prepare/unprepare.
