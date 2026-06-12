# Research: sources/linux/drivers/parisc/lba_pci.c

## Purpose
`lba_pci.c` is the PA-RISC PCI Lower Bus Adapter host bridge driver for Elroy, Mercury, and Quicksilver. It implements PCI config-space access, I/O port access, firmware/resource translation, PCI root bus creation, IRQ fixup through IOSAPIC, and LBA-specific hardware initialization and quirks.

## Important APIs/Data Structures
- `struct lba_device` and embedded `pci_hba_data` hold host bridge MMIO base, resources, bus numbers, IOMMU pointer, IOSAPIC object, hardware revision, and port bases.
- `elroy_cfg_ops` and `mercury_cfg_ops` implement PCI config read/write strategies for different LBA revisions.
- `lba_fixup_bus()` claims host/bridge resources, claims device BARs, initializes bridges, and calls `iosapic_fixup_irq()`.
- `lba_pat_resources()` and `lba_legacy_resources()` populate PCI resource windows from PAT firmware or legacy hardware/SBA routing.
- `lba_driver_probe()` is the main parisc probe entry point.
- `lba_set_iregs()` is called by SBA setup to program LBA IBASE/IMASK routing registers.

## Control Flow
`lba_init()` registers the parisc bridge driver. Probe maps the LBA registers, identifies Elroy/Mercury/Quicksilver revision, selects config ops, registers the integrated IOSAPIC, allocates and initializes `lba_device`, registers an HBA, initializes LBA error/arbitration modes, gathers PAT or legacy resources, handles LMMIO collision truncation, builds the PCI root resource list, creates the root bus, scans children, assigns resources on PAT systems, switches early Elroy into skip-probe mode after the scan, advances the global bus number, and adds discovered devices. Config access on older Elroy goes through a workaround sequence that saves state, disables DMA arbitration, enables smart mode, probes for master aborts, performs access, clears nonfatal errors, and restores state.

## Dependencies
The file depends on Linux PCI core APIs, PA-RISC PDC/PAT firmware, LBA register definitions from architecture headers, `iosapic_register()`/`iosapic_fixup_irq()`, `sba_get_iommu()`, `sba_distributed_lmmio()`, `sba_directed_lmmio()`, `iommu.h`, and global `pci_bios`/`pci_port` PA-RISC hooks.

## Integration Points
LBA is the bridge between PA-RISC parisc-device discovery and Linux PCI enumeration. It hands SAPIC state to `iosapic.c`, gets IOMMU state from `sba_iommu.c`, asks SBA for routed MMIO ranges on legacy systems, and publishes PCI port operations globally. PCI fixups at the end hide unusable Diva/Tosca built-in devices.

## Risks
The file carries many hardware-revision workarounds; changing config access ordering can cause master aborts or fatal PCI errors on older Elroy. Resource setup differs significantly between PAT and legacy firmware and can overlap with directed/distributed SBA ranges. Global `pci_port`, `pci_bios`, `astro_iop_base`, and `lba_next_bus` state assume orderly boot-time discovery. Some probe failure paths return success-like values or do not fully unwind mapped/allocated resources.

## Test/Build Signals
Runtime signals include bridge version logs, IOSAPIC registration, correct `/proc/ioports` and `/proc/iomem` PCI windows, successful root bus scanning, valid device IRQs, and no master-abort fatal errors during config probing. Test coverage should include Elroy pre-TR4, Mercury/Quicksilver, PAT and legacy PDC, 32-bit and 64-bit, bridge resource allocation, I/O port operations, and Diva/Tosca quirks.
