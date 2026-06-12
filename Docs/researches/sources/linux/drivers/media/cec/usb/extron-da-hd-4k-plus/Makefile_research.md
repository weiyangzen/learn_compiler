# Research: sources/linux/drivers/media/cec/usb/extron-da-hd-4k-plus/Makefile

## Purpose
This Makefile builds the Extron DA HD 4K Plus CEC driver composite object.

## Important APIs/Data Structures
It maps `CONFIG_USB_EXTRON_DA_HD_4K_PLUS_CEC` to `extron-da-hd-4k-plus-cec.o`. In this source snapshot, the C files define the Extron device and splitter helper logic that must be linked into that driver.

## Control Flow
There is no runtime flow. Kbuild uses the config symbol to decide whether to build the driver object.

## Dependencies
It depends on the parent Makefile descending into this directory and on the Extron Kconfig symbol being enabled.

## Integration Points
The object is the build endpoint for the Extron serio, V4L2, EDID, and CEC splitter implementation.

## Risks
Composite-object member declarations are not visible in this listed file; if defined elsewhere or generated, the build must still include both `extron-da-hd-4k-plus.c` and `cec-splitter.c` or helper symbols will be missing.

## Test/Build Signals
The expected signal is successful linkage of `extron-da-hd-4k-plus-cec.o` with no unresolved splitter helper symbols when the config is enabled.
