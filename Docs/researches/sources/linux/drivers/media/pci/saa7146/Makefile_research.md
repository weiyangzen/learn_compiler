# Research: sources/linux/drivers/media/pci/saa7146/Makefile

## Purpose

This Makefile maps saa7146 board-driver Kconfig symbols to object files and adds the local include path needed for media I2C helper headers. It is the build glue for the Hexium Gemini, Hexium Orion, and MXB modules.

## Important APIs and data structures

- `obj-$(CONFIG_VIDEO_MXB) += mxb.o` builds the Siemens-Nixdorf MXB driver.
- `obj-$(CONFIG_VIDEO_HEXIUM_ORION) += hexium_orion.o` builds the Hexium Orion driver.
- `obj-$(CONFIG_VIDEO_HEXIUM_GEMINI) += hexium_gemini.o` builds the Hexium Gemini driver.
- `ccflags-y += -I$(srctree)/drivers/media/i2c` makes local I2C media headers such as `tea6415c.h` and `tea6420.h` available.

## Control flow

The kernel build system expands each `obj-*` assignment according to the matching Kconfig value. Disabled symbols omit the object, module symbols compile separate modules, and built-in symbols link the object into the kernel image. The include flag applies to all objects in this directory.

## Dependencies

The Makefile depends on the Kconfig symbols defined in the sibling `Kconfig` file. The include path is needed by MXB for media I2C headers and is harmless for the Hexium objects.

## Integration points

This file integrates the local board drivers with the kernel media build. It relies on upper-level media PCI Makefiles to descend into this directory and on the Kconfig layer to set the three `CONFIG_VIDEO_*` variables.

## Risks

- Removing the I2C include path can break MXB compilation because it includes `tea6415c.h` and `tea6420.h`.
- Object names must stay aligned with module names documented in Kconfig help text.
- The file contains no shared saa7146 core object; these board drivers rely on `VIDEO_SAA7146_VV` being selected elsewhere.

## Test/build signals

Build signals are successful compilation of `mxb.o`, `hexium_orion.o`, and `hexium_gemini.o` when their Kconfig symbols are enabled. A targeted module build for this directory should show the expected object selection and no missing-header errors from `drivers/media/i2c`.
