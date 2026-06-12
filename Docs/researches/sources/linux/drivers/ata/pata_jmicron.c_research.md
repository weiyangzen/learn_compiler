# Research: sources/linux/drivers/ata/pata_jmicron.c

## Purpose
- Drives the PATA-facing functionality of JMicron IDE-class controllers running outside the normal AHCI configuration.
- Most of the hardware behavior is generic BMDMA; the file’s main value is figuring out how firmware mapped PATA and SATA ports onto the exposed IDE channels.

## Important APIs and Data Structures
- `port_type` distinguishes `PORT_PATA0`, `PORT_PATA1`, and `PORT_SATA`.
- `jmicron_pre_reset()` reads controller configuration registers `0x40` and `0x80` to determine whether each logical libata port corresponds to a real PATA port, a remapped secondary PATA port, or a SATA port.
- `jmicron_ops` only overrides `reset.prereset`, inheriting everything else from `ata_bmdma_port_ops`.

## Control Flow
- PCI probe goes through `jmicron_init_one()`, which defines a generic PATA-capable `ata_port_info` and delegates setup to `ata_pci_bmdma_init_one()`.
- During reset, `jmicron_pre_reset()` first verifies the logical port is enabled, resolves firmware remapping, decides cable type or SATA identity, and returns `-ENOENT` for nonexistent mappings.
- Once the port type is known, the rest of command execution is handled by generic libata BMDMA helpers.

## Dependencies
- Depends on PCI config-space access, libata PCI/BMDMA helpers, and ATA cable-type constants.
- Assumes firmware or BIOS has already chosen a sensible mapping policy for these multifunction controllers.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)` and a minimal custom `ata_port_operations` table.
- Shares the controller with AHCI-managed SATA functionality on typical systems, but can also expose SATA mappings through this legacy IDE path when firmware configured it that way.

## Risks
- Port mapping is firmware-dependent and not policy-driven by the driver; if firmware leaves an unexpected layout, probe semantics change accordingly.
- The same logical libata port can represent SATA or PATA, so incorrect mapping interpretation would lead to wrong cable assumptions and missing ports.
- The file intentionally avoids custom PIO/DMA programming, so it depends on the generic libata assumptions being valid for all supported JMicron legacy layouts.

## Test/Build Signals
- Build success is mainly compilation of the mapping logic and PCI registration boilerplate.
- Runtime signals are correct `-ENOENT` suppression for disabled/unmapped ports and successful cable classification during reset.
- There are no selftests; mixed-mode systems with both AHCI and legacy mappings are the meaningful validation target.
