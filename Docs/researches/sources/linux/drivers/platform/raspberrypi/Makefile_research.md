# Research: sources/linux/drivers/platform/raspberrypi/Makefile

## Purpose
This Makefile assembles the Raspberry Pi VCHIQ platform driver and optionally descends into the MMAL service directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_BCM2835_VCHIQ) += vchiq.o` creates a composite VCHIQ object.
- `vchiq-objs` contains `vchiq_core.o`, `vchiq_arm.o`, `vchiq_bus.o`, and `vchiq_debugfs.o`.
- `CONFIG_VCHIQ_CDEV` conditionally adds `vchiq_dev.o`.
- `obj-$(CONFIG_BCM2835_VCHIQ_MMAL) += vchiq-mmal/` builds the MMAL subdirectory.

## Control Flow
Kbuild composes `vchiq.o` from the interface implementation files when VCHIQ is enabled. If the character-device option is enabled, ioctl support is linked into the same module/object. The MMAL subdirectory is built independently under its own symbol.

## Dependencies
The Makefile depends on the adjacent Kconfig symbols and the listed source paths. The composite object assumes the core, platform, bus, and debugfs files link together as one driver.

## Integration Points
It links the platform probe/removal code, VCHIQ protocol core, bus registration, debugfs hooks, and optional miscdevice into the same build product. Kernel clients and userspace entry points therefore share one VCHIQ state implementation.

## Risks
Because `vchiq_dev.o` is conditional, code must tolerate stubs or absent char-device registration paths. Object ordering affects link-time symbol resolution but not runtime initialization beyond module init functions.

## Test/Build Signals
Build signals include `vchiq.o` containing the core/platform/bus/debugfs objects and, when `CONFIG_VCHIQ_CDEV=y`, the ioctl miscdevice object. `CONFIG_BCM2835_VCHIQ_MMAL` should trigger a recursive build of `vchiq-mmal/`.
