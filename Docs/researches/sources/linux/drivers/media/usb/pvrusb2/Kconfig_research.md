# Research: sources/linux/drivers/media/usb/pvrusb2/Kconfig

## Purpose
Defines Kconfig options for the Hauppauge WinTV-PVR USB2 driver, its sysfs interface, DVB support, and optional debug interface.

## Important APIs/Data Structures
- `VIDEO_PVRUSB2` is the main tristate driver option.
- `VIDEO_PVRUSB2_SYSFS` gates sysfs support.
- `VIDEO_PVRUSB2_DVB` gates ATSC/DVB support and selects frontend/tuner modules when auto-select is enabled.
- `VIDEO_PVRUSB2_DEBUGIFC` gates the debug sysfs command interface.

## Control Flow
The main option must be enabled before sysfs, DVB, or debug features can be selected. The Makefile uses these booleans to conditionally include `pvrusb2-sysfs.o`, `pvrusb2-debugifc.o`, and `pvrusb2-dvb.o` in the final `pvrusb2` object.

## Dependencies
The main driver depends on `VIDEO_DEV`, `I2C`, and `DVB_CORE`, and selects tuner, EEPROM, encoder, decoder, audio, and chip subdevice drivers. DVB support also depends on compatible built-in/module linkage against `DVB_CORE`.

## Integration Points
This file determines which PVRUSB2 source modules are compiled and which media frontend/tuner helpers are available to `pvrusb2-devattr.c` and `pvrusb2-dvb.c`.

## Risks
The main driver has a broad dependency footprint. DVB feature availability is sensitive to module-vs-built-in constraints and `MEDIA_SUBDRV_AUTOSELECT`.

## Test/Build Signals
Kconfig builds should produce the expected object composition for base-only, sysfs-enabled, DVB-enabled, and debug-interface configurations. Menuconfig should prevent invalid DVB linkage combinations.
