# Research: sources/linux/drivers/media/pci/cx25821/Makefile

## Purpose
Assembles the cx25821 driver objects according to Kconfig symbols.

## Important APIs/data structures
- `cx25821-y` aggregates `cx25821-core.o`, `cx25821-cards.o`, `cx25821-i2c.o`, `cx25821-gpio.o`, `cx25821-medusa-video.o`, and `cx25821-video.o`.
- `obj-$(CONFIG_VIDEO_CX25821)` builds the main `cx25821.o` module/object.
- `obj-$(CONFIG_VIDEO_CX25821_ALSA)` builds the separate `cx25821-alsa.o` module/object.

## Control flow
No runtime flow. Kbuild uses the variable assignments to link the main multi-object driver and the independent ALSA companion when their configuration symbols are enabled.

## Dependencies
Depends on Kbuild semantics and the Kconfig symbols defined in the local `Kconfig`.

## Integration points
Connects the source files in this directory to the kernel build. The split keeps audio in a separate module that can be enabled after the main PCI/V4L2 device module.

## Risks
Missing any implementation object from `cx25821-y` would create unresolved symbols or disabled functionality. Adding `cx25821-alsa.o` to the main object would change module lifetime and probing behavior.

## Test/build signals
`make` should produce `cx25821.o` when `CONFIG_VIDEO_CX25821` is set and `cx25821-alsa.o` when `CONFIG_VIDEO_CX25821_ALSA` is set.
