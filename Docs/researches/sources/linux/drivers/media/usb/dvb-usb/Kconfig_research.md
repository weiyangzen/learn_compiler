# Research: sources/linux/drivers/media/usb/dvb-usb/Kconfig

## Purpose
This Kconfig file defines configuration options for the legacy DVB USB framework and its supported USB DVB device drivers.

## Important APIs/Data Structures
The main symbol is `DVB_USB`, a tristate depending on `DVB_CORE`, `USB`, `I2C`, and `RC_CORE`, and selecting `CYPRESS_FIRMWARE`. `DVB_USB_DEBUG` enables extended debugging. Device symbols include `DVB_USB_A800` and many other legacy USB receiver drivers, each with dependency/select clauses for required demodulators, tuners, and helper modules.

## Control Flow
Kconfig control flow is declarative. Enabling `DVB_USB` exposes nested driver options. Selecting a device option adds the corresponding module to the build and may auto-select frontend/tuner subdrivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.

## Dependencies
This file depends on the kernel Kconfig system and media subsystem symbols. It references DVB frontend, tuner, video, and helper symbols used by drivers under the legacy `dvb-usb` directory.

## Integration Points
The `Makefile` maps these symbols to objects such as `dvb-usb-a800.o`. Driver C files rely on selected frontend/tuner modules matching the Kconfig dependency graph.

## Risks
Incorrect selects can produce link failures or runtime attach failures when required frontend/tuner modules are missing. Over-selecting can pull unwanted media subdrivers into configurations. Some options have additional dependency constraints to avoid built-in/module ordering problems.

## Test/Build Signals
Build signals include successful `oldconfig/menuconfig` visibility, correct object inclusion when symbols are enabled, and no unresolved symbols for selected drivers. For `DVB_USB_A800`, enabling the option should build `a800.c` with DiBcom and MT2060-related support.
