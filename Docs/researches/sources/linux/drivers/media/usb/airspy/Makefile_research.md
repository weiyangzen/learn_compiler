# Research: sources/linux/drivers/media/usb/airspy/Makefile

## Purpose
Builds the AirSpy USB SDR driver object when the AirSpy Kconfig symbol is enabled.

## Important APIs/Data Structures
The only kbuild assignment is `obj-$(CONFIG_USB_AIRSPY) += airspy.o`.

## Control Flow
Kbuild includes `airspy.o` in the built-in image or module build according to whether `CONFIG_USB_AIRSPY` is `y` or `m`. If the symbol is unset, no object is built from this directory.

## Dependencies
Depends on `CONFIG_USB_AIRSPY`, which is defined in the sibling Kconfig and reached from the USB SDR parent menu.

## Integration Points
The parent USB media Makefile descends into this directory when `CONFIG_USB_AIRSPY` is enabled. The local Makefile turns that symbol into the concrete `airspy.o` build target.

## Risks
There is no composite object list here; renaming the driver source or adding support files requires updating this Makefile. If parent traversal and local object selection diverge, module builds can silently miss files.

## Test/Build Signals
With `CONFIG_USB_AIRSPY=m`, kbuild should produce an `airspy` module. With the symbol unset, this directory should not emit objects.
