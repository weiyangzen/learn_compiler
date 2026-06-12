# Research: sources/linux/drivers/media/pci/saa7146/Kconfig

## Purpose

This Kconfig file defines build-time options for three saa7146-based PCI capture drivers: Hexium Gemini, Hexium HV-PCI6/Orion, and Siemens-Nixdorf MXB. It exposes each as a tristate module/built-in choice and declares the media, PCI, I2C, and subdriver dependencies needed for compilation and runtime probing.

## Important APIs and data structures

- `config VIDEO_HEXIUM_GEMINI` enables the `hexium_gemini` module and selects `VIDEO_SAA7146_VV`.
- `config VIDEO_HEXIUM_ORION` enables the `hexium_orion` module and selects `VIDEO_SAA7146_VV`.
- `config VIDEO_MXB` enables the `mxb` module, selects the saa7146 video/VBI helper layer, tuner support, and optionally autoselected I2C subdrivers.
- Dependency expressions use `depends on PCI && VIDEO_DEV && I2C`.

## Control flow

Kconfig controls whether the corresponding objects from the local Makefile are built. When a symbol is `m`, the related source file is built as a loadable module. When it is `y`, it is linked into the kernel. The `select` statements pull in common saa7146 video/VBI support and, for MXB, the dependent tuner and audio/video matrix subdrivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.

## Dependencies

All three options depend on PCI device support, the V4L2 device core, and I2C. MXB additionally depends on tuner and I2C media subdevices: SAA711x, TDA9840, TEA6415C, and TEA6420, with conditional selection for media subdriver autoselection.

## Integration points

This file integrates with the local Makefile through `CONFIG_VIDEO_HEXIUM_GEMINI`, `CONFIG_VIDEO_HEXIUM_ORION`, and `CONFIG_VIDEO_MXB`. It also integrates with the broader media Kconfig graph by selecting `VIDEO_SAA7146_VV`, which supplies the common capture and VBI helper layer used by the board drivers.

## Risks

- Missing `VIDEO_SAA7146_VV` would leave the board drivers without their shared V4L2/saa7146 helper API, so the `select` lines are essential.
- MXB hardware probing expects several I2C subdevices; disabling autoselection requires users to ensure those modules are available manually.
- These are legacy PCI analog/video capture drivers, so compile coverage may depend on less common media configuration combinations.

## Test/build signals

Useful build signals are visibility of each option in media PCI configuration, successful `M` module builds producing `hexium_gemini`, `hexium_orion`, and `mxb`, and dependency resolution that enables `VIDEO_SAA7146_VV`. Runtime signals are module load attempts that reach PCI ID matching and saa7146 extension registration.
