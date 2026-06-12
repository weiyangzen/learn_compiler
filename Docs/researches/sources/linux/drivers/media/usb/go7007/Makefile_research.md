# Research: sources/linux/drivers/media/usb/go7007/Makefile

## Purpose

This Makefile maps GO7007 Kconfig symbols to kernel objects and defines how the multi-object core and Sensoray modules are linked.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_GO7007) += go7007.o` builds the core multi-object driver.
- `obj-$(CONFIG_VIDEO_GO7007_USB) += go7007-usb.o` builds the USB transport module.
- `obj-$(CONFIG_VIDEO_GO7007_LOADER) += go7007-loader.o` builds the firmware loader.
- `obj-$(CONFIG_VIDEO_GO7007_USB_S2250_BOARD) += s2250.o` builds Sensoray board support.
- `go7007-y` links `go7007-v4l2.o`, `go7007-driver.o`, `go7007-i2c.o`, `go7007-fw.o`, and `snd-go7007.o` into the core object.
- `s2250-y` links `s2250-board.o` into the Sensoray object.

## Control Flow

There is no runtime flow. Kbuild expands the `obj-*` and `*-y` variables according to the selected configuration and compiles/links the relevant objects.

## Dependencies

- Depends on Kconfig symbols from the adjacent `Kconfig` file.
- The conditional `ccflags-$(CONFIG_VIDEO_GO7007_LOADER:m=y)` adds an include path to `drivers/media/common` when loader support is built as a module while matching the condition.

## Integration Points

- Places `go7007-driver.c` into the core `go7007.o` module together with V4L2, I2C, firmware construction, and ALSA support.
- Separates USB bus glue, loader support, and Sensoray board glue into their own objects.
- Coordinates with Kconfig help text that names the resulting modules.

## Risks

- Removing a file from `go7007-y` can compile the bus glue but leave exported core functions unresolved.
- The include-path condition for the loader is build-mode-sensitive; changing it can break modular loader compilation.
- Adding board support requires matching Kconfig and Makefile entries or it will be unreachable.

## Test/Build Signals

- Build the four relevant configuration combinations: core only, USB, loader, and Sensoray.
- Link errors around `go7007_*` symbols indicate an object was omitted from `go7007-y`.
- Module output names should match `go7007`, `go7007-usb`, `go7007-loader`, and `s2250`.
