# Research: sources/linux/include/linux/pci_ids.h

## Purpose
Provides shared PCI class, vendor, device, subvendor, and subdevice numeric constants for kernel code. The file is intentionally a central registry only for identifiers used by multiple drivers, with comments requiring numeric sorting by vendor and device.

## Important APIs/Data Structures
This header defines macros rather than functions or structs. The first block defines PCI class codes and subclasses such as storage, network, display, multimedia, memory, bridge, communication, system, input, docking, processor, serial bus, wireless, cryptographic, signal processing, accelerator, and unknown/other classes.

The rest of the file defines `PCI_VENDOR_ID_*`, `PCI_DEVICE_ID_*`, `PCI_SUBVENDOR_ID_*`, and `PCI_SUBDEVICE_ID_*` constants. These are consumed by PCI device ID tables, driver-match helper macros from `pci.h` such as `PCI_DEVICE`, `PCI_VDEVICE`, and `PCI_DEVICE_DATA`, quirk/fixup declarations, and vendor-specific helper tables such as DesignWare PCIe VSEC IDs.

## Control Flow
There is no runtime control flow. At compile time, drivers include this header, place constants into `struct pci_device_id` tables or conditional code, and the PCI core later uses those table values during device/driver matching.

## Dependencies
The header is self-contained except for its include guard. It is included by `pci.h` and by smaller PCI-related headers that need vendor IDs, such as `pcie-dwc.h`.

## Integration Points
PCI driver matching, module device tables, PCI quirks, firmware/device-specific workarounds, class-code checks like `pci_is_vga()` and `pci_is_display()`, and vendor-specific feature discovery depend on these symbols. Keeping shared IDs here avoids duplicate numeric literals across drivers.

## Risks
The file explicitly warns not to add IDs unless shared by multiple drivers. Adding private one-driver identifiers here increases global namespace noise. Sorting mistakes make maintenance harder, duplicate macro names can break builds, and incorrect numeric IDs cause drivers or quirks to match the wrong hardware. Class macros encode base/subclass/program-interface widths differently, so callers must use matching masks when building class ID tables.

## Test/Build Signals
Build signals are primarily compile-time: driver ID tables, quirk files, and helper headers should compile without duplicate macro definitions or missing constants. Review should verify numeric sort order and that new IDs are shared. Runtime confidence comes from PCI device matching, modalias/module autoload generation, and class-code based checks selecting expected devices.
