# Research: sources/linux/drivers/pci/controller/pcie-iproc.c

## Purpose
This file is the common Broadcom iProc PCIe host controller implementation shared by platform and BCMA wrappers. It handles SoC/revision-specific register maps, configuration-space access, PERST and link setup, outbound and inbound address translation, optional MSI steering, host bridge registration, removal, shutdown, and PAXC PCI fixups.

## Important APIs/Data Structures
Register offsets are abstracted by `enum iproc_pcie_reg` plus per-type offset tables for PAXB BCMA, PAXB, PAXB v2, PAXC, and PAXC v2. `struct iproc_pcie_ob_map` and `struct iproc_pcie_ib_map` describe supported outbound window sizes and inbound region layouts. The main state is `struct iproc_pcie` from `pcie-iproc.h`, whose fields select interface type, register table, resource windows, PHY, mapping needs, MSI steering, and PAXC quirks.

Public entry points are `iproc_pcie_setup()`, `iproc_pcie_remove()`, and `iproc_pcie_shutdown()`. PCI config operations are exposed through `iproc_pcie_ops`; PAXC bridge quirks are registered with `DECLARE_PCI_FIXUP_EARLY`.

## Control Flow
`iproc_pcie_setup()` first calls `iproc_pcie_rev_init()` to select register offsets and behavioral flags for the specific controller type. It initializes and powers the optional PHY, toggles PERST, invalidates previous mappings, programs outbound windows from host bridge resources when requested, programs inbound DMA ranges when requested, checks link state and root-port mode for external endpoints, enables INTx, optionally enables MSI or MSI steering, assigns host bridge ops/sysdata/map_irq, and calls `pci_host_probe()`.

Configuration access maps root-complex config through indirect registers and endpoint config through CFG_ADDR/CFG_DATA. PAXB v2/PAXC paths may use `iproc_pcie_config_read()` to retry config reads that return the hardware RRS marker and to reject unconfigured PAXC physical functions with stale device ID `0x168e`. APB error forwarding is temporarily disabled around endpoint config access when supported.

Outbound setup splits memory resources across OARR/OMAP windows according to supported window sizes and AXI offset. Inbound setup maps host `dma_ranges` into IARR/IMAP regions by type and exact supported size. MSI enablement resolves an MSI node from `msi-parent`/`msi-map`, optionally steers writes to a GICv3 ITS, then tries the internal iProc MSI controller. Remove stops/removes the root bus, disables MSI, and powers down the PHY.

## Dependencies
The file depends on PCI core host bridge and config helpers, OF PCI/MSI parsing, PHY framework, IRQ/GIC constants for ITS steering, resource list helpers, and the optional `pcie-iproc-msi.c` implementation behind `iproc_msi_init()` and `iproc_msi_exit()`.

## Integration Points
Wrappers fill `struct iproc_pcie` and call `iproc_pcie_setup()`. Device-tree host bridge resources feed outbound mapping, and `dma-ranges` feed inbound mapping through `host->dma_ranges`. External MSI steering supports only `arm,gic-v3-its` nodes. PCI core fixups correct PAXC class, MPS support, corrupted capability lists, and broken MSI parsing for specific Broadcom device IDs.

## Risks
The register table selected by `type` controls every subsequent MMIO access, so incorrect wrapper data is high impact. Outbound mapping requires alignment to controller-supported window sizes and may fall back to a minimum window size in the final slot. Inbound mapping requires exact size matches from `dma-ranges`; unsupported sizes fail setup. The RRS retry workaround can misinterpret a real config value equal to `0xffff0001`. PAXC unconfigured-PF rejection relies on stale device ID detection. MSI steering currently supports only GICv3 ITS.

## Test/Build Signals
Build requires PCI, OF PCI/MSI, PHY, and optional MSI support. Runtime logs include revision init failures, PHY init/power failures, mapping failures, inactive link or endpoint-mode detection, config read warning for PAXB v2, `not using iProc MSI`, and root-port link status after enumeration. Validation should cover PAXB, PAXB v2, PAXC, PAXC v2, outbound/inbound mapping DTs, external ITS MSI steering, internal MSI fallback, shutdown reset, and removal cleanup.
