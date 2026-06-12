# Research: sources/linux/drivers/cxl/Kconfig

## Purpose
Defines the configuration graph for the Linux CXL subsystem in this directory, including bus support, PCI discovery, ACPI platform enumeration, memory/region handling, RAS, features, and address-translation support.

## Important APIs/data structures
- `menuconfig CXL_BUS`: top-level switch for CXL support.
- Feature options such as `CXL_PCI`, `CXL_ACPI`, `CXL_MEM`, `CXL_REGION`, `CXL_RAS`, and `CXL_ATL`.
- Default/select relationships that pull in firmware table, DOE, EDAC, and related infrastructure.

## Control flow
This file controls build-time reachability of the CXL core and leaf drivers. Enabling `CXL_BUS` opens the rest of the menu, while specific options determine whether ACPI root discovery, PCI memdev handling, region management, RAS plumbing, and PRM-based address translation are compiled. Several options are `default CXL_BUS`, so the subsystem expands automatically once the bus layer is enabled.

## Dependencies
- PCI is mandatory at the top level.
- ACPI, LIBNVDIMM, SPARSEMEM, APEI, PRMT, and EDAC dependencies gate specific subfeatures.

## Integration points
- Drives the adjacent `Makefile` and `core/Makefile`.
- Explains why files like `acpi.c`, `cdat.c`, and `atl.c` are conditionally present in the build.

## Risks
- The menu is broader than the subset here; enabling the bus can implicitly include several optional components through defaults.
- Some options are production-sensitive, notably raw mailbox commands and region invalidation bypass testing.

## Test/build signals
- Primary signal is Kconfig resolution and symbol propagation into the CXL build.
- There are no runtime tests in this file; correctness is reflected by which CXL objects are compiled and linked.
