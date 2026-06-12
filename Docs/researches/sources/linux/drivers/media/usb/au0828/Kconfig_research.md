# Research: sources/linux/drivers/media/usb/au0828/Kconfig

## Purpose
This Kconfig file declares AU0828 support and its optional analog V4L2 and remote-control features.

## Important APIs/data structures
`VIDEO_AU0828` is the main tristate symbol for the Auvitek AU0828 USB bridge. `VIDEO_AU0828_V4L2` gates analog video/VBI support. `VIDEO_AU0828_RC` gates remote-controller support. The main symbol selects media-controller, DVB media-controller, I2C bit-banging, tveeprom, vb2 vmalloc, and common frontend/tuner drivers under autoselect.

## Control flow
Kernel configuration determines which AU0828 objects are included by the Makefile. The analog and RC options are bools layered on top of the base driver.

## Dependencies
The base driver requires I2C, INPUT, DVB core, USB, and VIDEO_DEV. Analog support further constrains VIDEO_DEV linkage. RC support depends on RC_CORE in a compatible built-in/module configuration.

## Integration points
The symbols are consumed by `au0828/Makefile` to include `au0828-video.o`, `au0828-vbi.o`, and `au0828-input.o` conditionally.

## Risks
Dependency changes can create invalid mixed built-in/module configurations, especially around V4L2 and RC core. Removing selected frontend/tuner dependencies can break common boards when media subdriver autoselect is enabled.

## Test/build signals
Build matrices should cover base-only, base plus analog, base plus RC, and all features. Expected module output is `au0828.ko` with optional analog and RC object code included according to configuration.
