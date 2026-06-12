# Research: sources/linux/drivers/cxl/Makefile

## Purpose
Defines the top-level object composition and build ordering for the CXL subsystem outside the `core/` directory.

## Important APIs/data structures
- `obj-y += core/`
- Conditional objects for `cxl_port.o`, `cxl_acpi.o`, `cxl_pmem.o`, `cxl_mem.o`, and `cxl_pci.o`
- Commented ordering constraints describing why `core`, `port`, `acpi`, `mem/pmem`, and `pci` are sequenced the way they are.

## Control flow
The Makefile encodes build/link order, not runtime logic. Its ordering comments are substantive: the core initializes first, ports come before root drivers like ACPI, mem/pmem appear before endpoint drivers, and PCI is linked last to mirror hardware enumeration. That ordering supports early enablement of CXL roots and memdevs during initialization.

## Dependencies
- Kconfig symbols `CONFIG_CXL_PORT`, `CONFIG_CXL_ACPI`, `CONFIG_CXL_PMEM`, `CONFIG_CXL_MEM`, and `CONFIG_CXL_PCI`.

## Integration points
- Links the `core/` directory with the non-core root/platform, memdev, and PCI discovery layers.
- Binds this subset’s `acpi.c` to the wider subsystem when `CONFIG_CXL_ACPI` is enabled.

## Risks
- Build ordering matters in the built-in case; changing it can alter initialization visibility between core, port, ACPI, and PCI layers.
- Feature presence is highly config-dependent, so runtime expectations must track link composition.

## Test/build signals
- Successful linking of the ordered CXL objects is the main build signal.
- The ordering comments themselves are an important maintenance signal for future edits.
