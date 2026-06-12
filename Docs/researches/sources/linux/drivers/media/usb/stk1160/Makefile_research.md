# Research: sources/linux/drivers/media/usb/stk1160/Makefile

## Purpose
Kbuild object composition for the STK1160 USB capture driver.

## Important APIs/Data Structures
- `stk1160-y` lists the constituent objects: core USB/probe code, V4L2 ioctl/queue code, isochronous video path, I2C adapter, and AC97 setup.
- `obj-$(CONFIG_VIDEO_STK1160) += stk1160.o` builds the aggregate module.

## Control Flow
No runtime flow exists. At build time, Kbuild links the listed objects into one `stk1160.o` target when the Kconfig symbol is enabled.

## Dependencies
Depends on `CONFIG_VIDEO_STK1160` and the symbols required by each constituent source file: USB, V4L2/vb2, I2C, SAA711x subdevice support, and sound AC97 headers.

## Integration Points
Defines the module boundary for all STK1160 source files. Internal functions declared in `stk1160.h` are resolved across the objects listed here.

## Risks
Dropping one object can compile-fail through unresolved symbols or, worse, remove a subsystem path such as AC97 setup or isochronous handling. New source splits must be added to `stk1160-y`.

## Test/Build Signals
A module build should show all five objects compiled and linked into `stk1160.ko`. Unresolved `stk1160_*` symbols indicate this object list is out of sync with the source files.
