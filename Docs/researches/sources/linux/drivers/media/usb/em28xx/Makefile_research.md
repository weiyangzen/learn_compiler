# Research: sources/linux/drivers/media/usb/em28xx/Makefile

## Purpose
The em28xx `Makefile` maps EM28xx Kconfig symbols to core, V4L2, ALSA, DVB, and remote-control kernel objects and adds include paths for tuner and DVB frontend headers.

## Important APIs/Data Structures
Object composition is declared through `em28xx-y`, `em28xx-v4l-objs`, `em28xx-alsa-objs`, and `em28xx-rc-objs`. Conditional `obj-$(CONFIG_...)` lines build `em28xx.o`, `em28xx-v4l.o`, `em28xx-alsa.o`, `em28xx-dvb.o`, and `em28xx-rc.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates the selected configuration symbols and includes the corresponding object lists in the build.

## Dependencies
The file depends on Kconfig symbols defined in `Kconfig`. It also adds `drivers/media/tuners` and `drivers/media/dvb-frontends` to `ccflags-y`, allowing local source files to include tuner and frontend headers.

## Integration Points
This Makefile is the build companion to the em28xx Kconfig file. Core object aggregation includes `em28xx-core.o`, `em28xx-i2c.o`, `em28xx-cards.o`, and `em28xx-camera.o`; optional modules correspond to analog video/VBI, audio, DVB, and input support.

## Risks
Object membership must stay aligned with Kconfig help text and source-level symbol ownership. Missing include paths would break tuner/frontend includes; stale object lists would omit feature code despite enabled config symbols.

## Test/Build Signals
Build signals are generated modules matching enabled config symbols and successful compilation with tuner/frontend includes. Configuration matrix testing should check base-only, V4L2, ALSA, DVB, and RC combinations.
