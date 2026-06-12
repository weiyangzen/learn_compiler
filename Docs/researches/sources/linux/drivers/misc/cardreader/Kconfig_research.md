# Research: sources/linux/drivers/misc/cardreader/Kconfig

## Purpose
Defines Kconfig options for PCI and USB miscellaneous card reader controller drivers from Alcor Micro and Realtek.

## Important APIs/Data Structures
Options are `MISC_ALCOR_PCI`, `MISC_RTSX_PCI`, and `MISC_RTSX_USB`. All are tristate options. The PCI options depend on `PCI` and select `MFD_CORE`; the USB option depends on `USB` and selects `MFD_CORE`.

## Control Flow
There is no runtime flow. Enabling an option causes Kbuild to compile the matching controller glue, which then creates MFD child devices for card-specific host drivers.

## Dependencies
The Alcor and Realtek PCI readers require PCI and MFD core. The Realtek USB reader requires USB and MFD core. The help text lists supported controller families and card types.

## Integration Points
Consumed by `sources/linux/drivers/misc/cardreader/Makefile`. The options enable parent controller drivers that expose SD/MMC, Memory Stick, or related card functions through child devices.

## Risks
The Realtek PCI option covers many chip variants through a composite object. Missing one variant object from the Makefile would create unresolved init-param references in the shared PCI core, while Kconfig only exposes the single high-level option.

## Test/Build Signals
Build checks are module/built-in artifacts for `alcor_pci`, `rtsx_pci`, and `rtsx_usb`. Runtime validation is PCI/USB device ID matching and creation of MFD child devices.
