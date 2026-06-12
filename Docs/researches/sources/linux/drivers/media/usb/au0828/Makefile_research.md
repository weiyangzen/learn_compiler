# Research: sources/linux/drivers/media/usb/au0828/Makefile

## Purpose
This Makefile assembles the AU0828 USB bridge module from common, DVB, I2C, board, optional analog, and optional remote-control objects.

## Important APIs/data structures
The core `au0828-objs` list always includes `au0828-core.o`, `au0828-i2c.o`, `au0828-cards.o`, and `au0828-dvb.o`. Conditional blocks add `au0828-video.o` and `au0828-vbi.o` for `CONFIG_VIDEO_AU0828_V4L2=y`, and `au0828-input.o` for `CONFIG_VIDEO_AU0828_RC=y`.

## Control flow
Kbuild links the listed objects into `au0828.o` when `CONFIG_VIDEO_AU0828` is enabled. Include flags add tuner and DVB frontend headers required by the board, analog, and DVB source files.

## Dependencies
It depends on Kconfig to decide object inclusion. The include paths expose headers for tuners such as XC5000/MXL5007T/TDA18271 and demodulators such as AU8522.

## Integration points
The Makefile is the build boundary for all AU0828 features. Optional objects rely on inline stubs in `au0828.h` when their Kconfig symbols are disabled.

## Risks
Because analog and RC are compile-time optional, moving functions between files can create unresolved references unless the stubs and object list are updated together.

## Test/build signals
Expected signals are clean builds for `CONFIG_VIDEO_AU0828=m`, with and without `CONFIG_VIDEO_AU0828_V4L2` and `CONFIG_VIDEO_AU0828_RC`.
