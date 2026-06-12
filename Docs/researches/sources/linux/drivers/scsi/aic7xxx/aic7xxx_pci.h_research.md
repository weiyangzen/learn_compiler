# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_pci.h

## Purpose

This header defines the packed PCI and subsystem ID constants used to recognize AIC7xxx-family adapters. It is a data header for the Linux PCI ID table and the product identity table in `aic7xxx_pci.c`.

## Important APIs/Data Structures

There are no functions or structs in this file. Its important API is the set of 64-bit `ID_*` constants and masks. The 64-bit layout is used by `ahc_compose_id()` in `aic7xxx_pci.c`: device ID in the high 16 bits, vendor ID next, subdevice next, and subvendor in the low 16 bits.

The masks include `ID_ALL_MASK` for exact matches, `ID_DEV_VENDOR_MASK` for device/vendor-only matches, `ID_9005_GENERIC_MASK` for generic Adaptec `0x9005` matches, `ID_9005_SISL_MASK` for excluding SISL devices, and `ID_AIC7895_ARO_MASK` for ARO variants.

## Control Flow

This header has no runtime control flow. At compile time, `aic7xxx_osm_pci.c` uses the constants to build Linux `pci_device_id` entries, while `aic7xxx_pci.c` uses the same constants to build richer `ahc_pci_identity` entries with names and setup callbacks. Matching behavior is determined by the mask paired with each constant.

## Dependencies

The file has only an include guard and literal constants. It is included by both the OS-specific PCI glue and the core PCI configuration file. The constants assume the composed-ID format implemented by `ahc_compose_id()` and the `ID()`/`ID16()` macros available from the included driver headers.

## Integration Points

Adding support for a board generally requires adding a constant here, adding a Linux PCI ID-table entry in `aic7xxx_osm_pci.c`, and adding a named identity-table entry with a setup routine in `aic7xxx_pci.c`. Generic chip IDs at the bottom of the file allow fallback probing when exact subsystem IDs are unknown.

## Risks

The constants are easy to misread because they combine four PCI fields into one hexadecimal literal. A wrong mask can make a specific board match as a generic chip, or make unrelated devices attach to this driver. Since several constants intentionally zero or wildcard subsystem fields, identity-table ordering and mask specificity are important.

## Test/Build Signals

Build signals are successful compilation of files that include this header. Runtime signals are PCI match coverage: expected adapters should appear in the Linux module alias table and should resolve to the intended `ahc_pci_identity` description and setup function rather than a generic fallback or exclusion.
