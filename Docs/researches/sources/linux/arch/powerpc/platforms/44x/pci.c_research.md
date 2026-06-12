# Research: sources/linux/arch/powerpc/platforms/44x/pci.c

## Purpose
Shared PCI, PCI-X, and PCIe host-bridge support for PPC4xx/44x systems. It parses DT resources, configures outbound/inbound windows, initializes per-SoC PCIe cores, and registers Linux PCI host controllers.

## Important APIs/Data Structures
- `ppc4xx_parse_dma_ranges()`: validates and records a single global DMA window.
- Bridge-specific setup paths:
  - PCI 2.x: `ppc4xx_probe_pci_bridge()`, `ppc4xx_configure_pci_PMMs()`, `ppc4xx_configure_pci_PTMs()`
  - PCI-X: `ppc4xx_probe_pcix_bridge()`, `ppc4xx_configure_pcix_POMs()`, `ppc4xx_configure_pcix_PIMs()`
  - PCIe: `struct ppc4xx_pciex_port`, `struct ppc4xx_pciex_hwops`, `ppc4xx_pciex_port_init()`, `ppc4xx_pciex_port_setup_hose()`
- PCIe config-space ops `ppc4xx_pciex_read_config()` and `ppc4xx_pciex_write_config()`.

## Control Flow
- `ppc4xx_pci_find_bridges()` walks DT nodes for PCIe, PCI-X, and PCI bridges and dispatches to the matching probe path.
- Each bridge path maps registers, allocates a `pci_controller`, parses OF ranges, programs outbound windows and inbound DMA mappings, and leaves the hose for later PCI enumeration.
- PCIe adds a hardware-ops layer selected by compatible string (`440spe`, `460ex`, `460sx`, `apm821xx`, `476fpe`) that performs core initialization, reset/link checks, UTL setup, and per-port hose configuration.
- PCIe config reads temporarily suppress machine-check assertion around potentially invalid config transactions and synthesize CRS behavior.

## Dependencies
- OF address/range parsing, DCR accessors, PCI host-bridge infrastructure, many SoC-specific register definitions from `pci.h`, and `mmu_decl.h` for `total_memory`.

## Integration Points
- Core PCI bring-up path for most 44x boards.
- Installs PCI host bridge resources and config-space accessors consumed by generic PCI enumeration.
- Coordinates with MSI support, SWIOTLB assumptions, and board-level machine descriptors that call `pci_set_flags()` or `pci_add_flags()`.

## Risks
- This file is full of SoC-specific magic values and window-size assumptions; mistakes break enumeration or DMA globally.
- DMA window logic enforces one global `pci_dram_offset`; mixed bridges with incompatible DMA ranges fail.
- PCIe link and reset handling is timing-sensitive and DT-dependent.

## Test/Build Signals
- Build signal is successful compilation across the enabled bridge types and SoC families.
- Runtime signals include bridge discovery, coherent DMA-window logs, successful PCI enumeration, working config-space access, and link-up messages for PCIe ports.
