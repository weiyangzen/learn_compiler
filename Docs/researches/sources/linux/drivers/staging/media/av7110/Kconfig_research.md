# Research: sources/linux/drivers/staging/media/av7110/Kconfig

## Purpose
This Kconfig file defines configuration options for the staging AV7110 full-featured DVB card driver, optional IR support, optional OSD support, and the SP8870 frontend retained for AV7110 use.

## Important APIs/Data Structures
`DVB_AV7110` is the main tristate option. It depends on DVB core, PCI, I2C, and video-device support, selects the SAA7146 video interface, EEPROM support, and optional frontend/dish-control drivers under auto-selection. `DVB_AV7110_IR` is a hidden bool tied to RC core availability. `DVB_AV7110_OSD` controls firmware OSD support. `DVB_SP8870` is offered inside the `DVB_AV7110` block.

## Control Flow
Kconfig dependency resolution enables the driver only when required subsystems are present, pulls in selected helpers/frontends, and exposes OSD/SP8870 choices conditionally.

## Dependencies
The configuration depends on DVB, PCI, I2C, VIDEO_DEV, RC core when IR is enabled, and several media frontend/tuner symbols.

## Integration Points
The Makefile consumes these symbols to build `dvb-ttpci.o`, optional IR object code, and `sp8870.o`. Source files use `CONFIG_DVB_AV7110_OSD` and `CONFIG_DVB_AV7110_IR` guards.

## Risks
The driver requires external firmware. Incorrect dependency/select choices can create missing symbols or hide required frontend drivers. The OSD help explicitly notes nonstandard firmware behavior.

## Test and Build Signals
Build signals include successful `CONFIG_DVB_AV7110=m/y` builds with selected frontend drivers. Runtime signals include firmware load, DVB adapter registration, optional IR registration, and OSD device availability when enabled.
