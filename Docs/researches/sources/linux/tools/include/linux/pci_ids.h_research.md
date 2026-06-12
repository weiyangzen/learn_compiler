# Research: sources/linux/tools/include/linux/pci_ids.h

## Purpose

`pci_ids.h` is a shared numeric registry for PCI class, vendor, device, subvendor, and subdevice identifiers used by Linux tools code that mirrors kernel PCI naming. It avoids scattering raw hexadecimal IDs through host-side tools and keeps shared device identifiers in the same sorted macro style as the kernel header.

## Important APIs/Data Structures

The file exposes preprocessor constants only. The first block defines class codes such as `PCI_BASE_CLASS_STORAGE`, `PCI_CLASS_STORAGE_SATA_AHCI`, `PCI_BASE_CLASS_NETWORK`, bridge classes, serial/modem interface codes, and many other base/subclass combinations. The rest of the file defines `PCI_VENDOR_ID_*`, `PCI_DEVICE_ID_*`, `PCI_SUBVENDOR_ID_*`, and `PCI_SUBDEVICE_ID_*` macros for hardware matching.

## Control Flow

There is no runtime control flow. Compile-time consumers include the header, compare PCI configuration-space class/vendor/device fields against the macros, and let the compiler substitute numeric constants.

## Dependencies

The file has only an include guard and does not include other headers. Its comments impose a maintenance dependency on numeric sorting by vendor and device ID and on keeping only definitions shared by multiple drivers.

## Integration Points

The header integrates tools-side PCI parsing, perf tooling, tracing helpers, or generated host utilities with Linux PCI naming. It is especially useful where code reports recognized hardware or matches devices without including the full kernel include tree.

## Risks

The main risk is staleness: IDs must track kernel-side definitions closely enough for tools to recognize current devices. Because the values are plain macros, duplicate names, unsorted insertions, or incorrect hex values are caught only by review or by consumer behavior.

## Test/Build Signals

Build signals are successful preprocessing and compilation of PCI-aware tools. Behavioral signals include device matching tests or real hardware probes resolving expected class/vendor/device names, plus diff checks against the upstream kernel header when this source snapshot is refreshed.
