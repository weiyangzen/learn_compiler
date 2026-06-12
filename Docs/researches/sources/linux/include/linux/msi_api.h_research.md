# Research: sources/linux/include/linux/msi_api.h

## Purpose
`msi_api.h` provides the small driver-facing MSI API surface for domain IDs and mapping device MSI indexes to Linux IRQ numbers.

## Important APIs/Data Structures
It forward-declares `struct device`, defines `enum msi_domain_ids` for default, PCI/MSI-X, platform, wired-to-MSI, device-MSI, and architecture-reserved domains, defines `struct msi_map`, `MSI_ANY_INDEX`, declares `msi_domain_get_virq()`, and provides `msi_get_virq()` for the default domain.

## Control Flow
Drivers or subsystem code request the Linux virtual IRQ for a device MSI index and domain. The returned mapping is used for interrupt setup; `MSI_ANY_INDEX` can represent allocations where the core chooses an index.

## Dependencies
It depends on `UINT_MAX` and device declarations supplied by including code; this header intentionally avoids the internal descriptor-heavy `msi.h` surface.

## Integration Points
Included by device drivers and subsystem APIs that need IRQ numbers for allocated MSI vectors without manipulating internal descriptors.

## Risks
Confusing domain IDs can return the wrong IRQ or no IRQ. Drivers should use this API rather than internal `struct msi_desc` access.

## Test/Build Signals
Build signals include driver compilation against the public MSI API. Runtime signals include successful IRQ lookup after MSI allocation and correct behavior across default and non-default MSI domains.
