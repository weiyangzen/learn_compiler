# Research: sources/linux/arch/powerpc/include/asm/io.h

## Purpose
Implements PowerPC MMIO, port I/O, ioremap, and address-translation helpers. This is the architecture's main I/O access header and one of the most central low-level interfaces in the PPC tree.

## Important APIs/Data Structures
- Global base state: `isa_io_base`, `pci_io_base`, `pci_dram_offset`, `isa_mem_base`, `isa_io_special`, and optional `isa_bridge_pcidev`.
- Low-level MMIO accessors: `in_8`, `in_{le,be}{16,32,64}`, `out_*`, plus `_ins*`, `_outs*`, `_memcpy_*io`, and `_memset_io`.
- Standard Linux-style wrappers: `readb/readw/readl/readq`, `write*`, `ins*`, `outs*`, `memcpy_{to,from}io`, `ioport_map`, `ioremap*`, `iounmap`, `virt_to_phys`, `phys_to_virt`, `virt_to_bus`, and `bus_to_virt`.
- `struct ppc_pci_io` optionally supplies hookable port-I/O implementations.

## Control Flow
- Build configuration selects base-address interpretation for PCI vs non-PCI and PPC32 vs PPC64.
- MMIO reads and writes use architecture-specific inline assembly with ordering instructions and `mmiowb_set_pending()`.
- Port-I/O wrappers either go through PCI hook functions, EEH-safe accessors, or direct `_IO_BASE` translation depending on configuration.
- 64-bit big-endian/little-endian helpers adapt swapped vs native access semantics.
- Ioremap helpers are declared here for out-of-line platform mapping implementations.

## Dependencies
- Depends on page, MMU, byteorder, delay, synchronization, mmiowb, PCI, and optional EEH infrastructure.
- Includes macro-generated port-I/O definitions from `io-defs.h`.

## Integration Points
- Nearly every PowerPC driver and platform file that touches I/O space depends on this header.
- Integrates with EEH fault handling, legacy ISA access, PCI I/O hooks, MMIO barriers, and generic ioremap APIs.

## Risks
- Ordering and endianness semantics are critical; subtle mistakes can break device communication under load.
- The header multiplexes many platform modes, so regressions may only appear on rare combinations like indirect PIO, EEH, or PPC32.
- Address-conversion helpers must remain consistent with platform memory-map assumptions.

## Test/Build Signals
- Compile-time coverage is broad because this header is foundational.
- Runtime validation should include MMIO endianness, posted-write behavior, EEH fault paths, legacy I/O port access, and ioremap mappings.
