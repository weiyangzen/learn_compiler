# Research: sources/linux/drivers/ata/ata_generic.c

## Purpose
`ata_generic.c` is a minimal PCI ATA driver that binds generic IDE-class controllers to libata when no more specific low-level driver should own the device. Its design assumption is that firmware already configured timings and transfer policy, so the driver avoids retuning hardware and instead reflects existing controller state into libata's device model.

## Important APIs and Data Structures
- `generic_set_mode(struct ata_link *link, struct ata_device **unused)`: populates each enabled device's `pio_mode`, `dma_mode`, `xfer_mode`, `xfer_shift`, and `ATA_DFLAG_PIO` state based on bus-master DMA status bits or a force-DMA quirk.
- `is_intel_ider(struct pci_dev *dev)`: distinguishes Intel IDE-R virtual/remapped interfaces from normal Intel IDE controllers by probing PCI config offsets `0xF8` and `0x40`.
- `ata_generic_init_one(struct pci_dev *dev, const struct pci_device_id *id)`: probe path that filters candidate devices, applies vendor quirks, and delegates host bring-up to `ata_pci_bmdma_init_one()`.
- `generic_port_ops`: inherits from `ata_bmdma_port_ops`, overrides `cable_detect` with `ata_cable_unknown`, and overrides `set_mode` with `generic_set_mode`.
- `ata_generic[]`: PCI ID table with explicit legacy devices, Intel IDE-R matching, and a final generic IDE class catch-all gated by `all_generic_ide`.

## Control Flow
Probe begins in `ata_generic_init_one()`. The function first rejects broad IDE-class matches unless the module parameter `all_generic_ide` is enabled. Intel IDE-class devices are then further filtered through `is_intel_ider()` so ordinary Intel controllers can fall through to `ata_piix` or older Intel-specific drivers.

After device-class filtering, the probe applies a small set of hard-coded exclusions for known multi-function or special-case controllers, verifies that PCI I/O decoding is already enabled, clears the simplex bit for ALi parts, and explicitly enables/pins ATI devices. Host creation is then handed to `ata_pci_bmdma_init_one()` with a single `ata_port_info` template that exposes PIO4, MWDMA2, and UDMA5 capabilities.

During mode setup, `generic_set_mode()` does not program timing registers. Instead it inspects the BMDMA status register bits 5 and 6, or forces DMA-visible state when the PCI ID entry carries `ATA_GEN_FORCE_DMA`. Each device is then marked as effectively PIO or DMA configured, with transfer metadata derived from IDENTIFY data via `ata_id_xfermask()`.

## Dependencies
- PCI core for config-space reads/writes and device enablement.
- libata PCI/BMDMA helpers such as `ata_pci_bmdma_init_one()`, `ata_pci_remove_one()`, and `ata_pci_device_suspend()/resume()`.
- SCSI host template wiring through `ATA_BMDMA_SHT(DRV_NAME)`.
- MMIO accessors `ioread8()` for the bus-master DMA status register.

## Integration Points
- Registers as PCI driver `ata_generic_pci_driver` through `module_pci_driver()`.
- Supplies `(void *)id` as `host->private_data`, allowing `generic_set_mode()` to inspect PCI-ID-specific driver flags later.
- Coexists with more specialized ATA drivers by refusing generic IDE-class matches unless explicitly requested and by rejecting non-IDE-R Intel controllers.
- Exposes the module parameter `all_generic_ide` to widen driver claim behavior.

## Risks
- The driver trusts firmware timing decisions and does not validate that BIOS-programmed modes are safe or optimal.
- DMA/PIO state is inferred from the BMDMA enable bits rather than from explicit timing registers, so mismatches between controller state and actual device configuration can propagate into libata bookkeeping.
- The Intel IDE-R heuristic relies on undocumented PCI config semantics; if a future-compatible device violates those assumptions, probe ownership could be wrong.
- Broad IDE-class matching is intentionally dangerous enough to be module-parameter gated, reflecting the risk of stealing devices from vendor drivers or from hardware needing fixups.

## Test and Build Signals
- Build-time PM hooks are present only under `CONFIG_PM_SLEEP`.
- Toshiba IDs are conditionally compiled out when `CONFIG_PATA_TOSHIBA` is enabled, showing intended mutual exclusion with a more specific driver.
- The file is self-registering as a loadable PCI module with `MODULE_DEVICE_TABLE(pci, ata_generic)`, so successful compilation requires the libata PCI/SCSI support path and the listed PCI IDs to resolve.
