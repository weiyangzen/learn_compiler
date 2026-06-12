# Research: sources/linux/drivers/char/agp/parisc-agp.c

## Purpose
`parisc-agp.c` provides AGP GART support for HP PA-RISC Quicksilver/Pluto systems. Instead of building a standalone GATT allocation scheme, it shares the platform IOMMU page directory and exposes a fake PCI AGP bridge to the generic AGP core.

## Important APIs and Data Structures
- `_parisc_agp_info` stores IOC and LBA register bases, capability offset, shared GATT pointer, aperture base/size, and I/O page geometry.
- Bridge callbacks are `parisc_agp_fetch_size()`, `parisc_agp_configure()`, `parisc_agp_tlbflush()`, `parisc_agp_create_gatt_table()`, `parisc_agp_insert_memory()`, `parisc_agp_remove_memory()`, `parisc_agp_mask_memory()`, and `parisc_agp_enable()`.
- Platform discovery/setup helpers are `agp_ioc_init()`, `lba_find_capability()`, `agp_lba_init()`, `parisc_agp_setup()`, `find_quicksilver()`, and `parisc_agp_init()`.

## Control Flow
- Module init looks for a Pluto SBA, searches its children for a Quicksilver LBA, and then calls `parisc_agp_setup()` with IOC and LBA base addresses.
- IOC setup determines I/O page size, derives GART base/size inside the IOVA space, and points `info->gatt` into the reserved shared IO PDIR region after verifying the `SBA_AGPGART_COOKIE`.
- LBA setup finds the AGP capability in LBA config space.
- `parisc_agp_setup()` fabricates a PCI device, allocates an AGP bridge, attaches `parisc_agp_driver`, and registers it with the AGP core.
- Insert/remove expand each kernel page into one or more I/O-page-sized GATT entries, encode PA-RISC coherence information in `parisc_agp_mask_memory()`, flush directory cache lines with `asm_io_fdc()`, and then invalidate the IOC TLB.

## Dependencies
- Depends on PA-RISC platform headers (`parisc-device.h`, `ropes.h`), SBA/IOC register definitions, AGP core interfaces, and low-level cache/TLB synchronization primitives.
- Uses a fake PCI device because the generic AGP layer expects `struct pci_dev`.

## Integration Points
- Integrates downward with PA-RISC platform discovery and the shared SBA IOMMU page directory.
- Integrates upward with the generic AGP core through a custom `agp_bridge_driver` that advertises `cant_use_aperture = true`.

## Risks
- The implementation assumes the IO PDIR contains a reserved AGPGART cookie and that the shared IOMMU layout matches platform expectations.
- Coherence index encoding in `parisc_agp_mask_memory()` is architecture-specific and opaque.
- Because the aperture is effectively an IOVA window rather than a conventional x86-style AGP BAR, generic assumptions can fail if this file is modified without PA-RISC context.

## Test/Build Signals
- Runtime bring-up depends on finding Pluto and Quicksilver hardware nodes and a valid AGP capability in LBA registers.
- Error messages around invalid IOTLB page size, missing cookie, or invalid capability ID are the main negative signals.
- There are no local tests; success means the fake bridge registers and can insert/remove memory without IOC faults.
