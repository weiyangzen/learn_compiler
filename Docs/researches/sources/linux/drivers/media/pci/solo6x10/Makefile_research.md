# Research: sources/linux/drivers/media/pci/solo6x10/Makefile

## Purpose
This Makefile defines the multi-object `solo6x10` media driver and ties it to the `CONFIG_VIDEO_SOLO6X10` Kconfig symbol.

## Important APIs/data structures
- `solo6x10-y` lists the linked implementation units: core, I2C, P2M DMA, V4L2 display capture, TW28 decoder, GPIO, display setup, encoder setup, V4L2 encoder, G.723 audio, and EEPROM.
- `obj-$(CONFIG_VIDEO_SOLO6X10) += solo6x10.o` controls module/built-in construction.

## Control flow
There is no runtime flow. Kbuild compiles each listed `.o` and links them into one driver object when enabled.

## Dependencies
The file depends on `CONFIG_VIDEO_SOLO6X10` from Kconfig. The listed objects have cross-file calls: for example core calls init/exit routines implemented by P2M, display, GPIO, TW28, V4L2, encoder, audio, and I2C units.

## Integration points
The listed files form one driver with a shared `struct solo_dev`. The source files in this work item are only a subset of the module; successful linking also requires unlisted companion files referenced by `solo6x10-y`.

## Risks
Ordering in `solo6x10-y` does not determine runtime init order; `solo6x10-core.c` controls that. Adding new exported routines in companion files without adding the object here would produce link errors. Removing a listed object would break core probe/remove or sysfs paths.

## Test/build signals
Build success produces `solo6x10.o`. Link errors for `solo_*_init`, `solo_*_exit`, or ISR helpers usually indicate a missing object in this Makefile or a mismatched prototype.
