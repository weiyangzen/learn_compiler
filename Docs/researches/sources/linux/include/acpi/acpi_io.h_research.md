# Research: sources/linux/include/acpi/acpi_io.h

## Purpose
`acpi_io.h` declares Linux ACPI memory-mapping helpers used by ACPICA's OS services layer and ACPI table/register access code. It provides the default `acpi_os_ioremap()` implementation and prototypes for mapping physical addresses and Generic Address Structures.

## Important APIs/data structures
Important APIs are `acpi_os_ioremap()`, `acpi_os_map_iomem()`, `acpi_os_unmap_iomem()`, `acpi_os_get_iomem()`, `acpi_os_map_generic_address()`, and `acpi_os_unmap_generic_address()`. The global `acpi_permanent_mmap` controls whether mappings can be treated as permanent. The key structure used by the generic-address helpers is `struct acpi_generic_address`.

## Control flow
When ACPI code needs a table, MMIO register, or GAS-backed register, it maps the physical range through `acpi_os_map_iomem()` or `acpi_os_map_generic_address()`, accesses it, and unmaps through the paired unmap function. If the architecture does not override `acpi_os_ioremap`, the default maps with `ioremap_cache()`.

## Dependencies
The file depends on Linux `linux/io.h`, architecture-specific ACPI definitions from `asm/acpi.h`, ACPICA address types such as `acpi_physical_address` and `acpi_size`, and `struct acpi_generic_address` from table definitions.

## Integration points
This header sits between ACPICA OSL prototypes in `acpiosxf.h`, Linux implementation code, and low-level architecture I/O mapping. It is used by ACPI table mapping, FADT/GAS register access, and code that needs cached or persistent mappings for ACPI physical memory.

## Risks
Mapping attributes are hardware-sensitive. A cached mapping is correct for some ACPI tables but may be wrong for device MMIO registers unless overridden. Map/unmap pairing and `__iomem` typing must be preserved. Permanent mappings can leak address space if used for short-lived access.

## Test/build signals
Build signals include architecture coverage where `acpi_os_ioremap` is both provided and not provided. Runtime signals include successful ACPI table access, no sparse `__iomem` warnings, correct unmap behavior, and stable access to GAS-backed registers.
