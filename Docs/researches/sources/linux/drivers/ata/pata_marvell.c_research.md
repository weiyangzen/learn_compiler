# Research: sources/linux/drivers/ata/pata_marvell.c

## Purpose
- Exposes Marvell legacy-mode ATA functionality, primarily the PATA port on parts that can also present SATA functionality.
- Keeps controller-specific logic minimal: decide whether the PATA port is actually active, classify cable type, and otherwise let generic libata BMDMA code run the transport.

## Important APIs and Data Structures
- `marvell_pata_active()` inspects device-specific state on the 88SE6145 by temporarily mapping BAR5 and checking whether the PATA function is enabled.
- `marvell_pre_reset()` suppresses probing on inactive PATA ports.
- `marvell_cable_detect()` distinguishes the first port’s PATA cable type from the second logical port, which is treated as a legacy SATA mapping.
- Two `ata_port_info` templates differ mainly in UDMA capability for PATA vs. the SATA-mapped second port.

## Control Flow
- Probe enters `marvell_init_one()`, selects the second-port template or dummy port depending on device ID, and optionally declines binding if AHCI is enabled and the PATA port is inactive.
- `ata_pci_bmdma_init_one()` performs the rest of host setup using the chosen templates.
- During reset, `marvell_pre_reset()` rechecks active-port status for the special 6145 case before allowing libata probing to continue.
- Cable detection then decides between 40-wire, 80-wire, unknown PATA, or SATA depending on logical port number and mapped registers.

## Dependencies
- Depends on PCI resource mapping, libata BMDMA support, and optional coexistence with the AHCI driver.
- Uses only small amounts of MMIO and otherwise relies on standard libata PCI support.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)` and `ata_pci_bmdma_init_one()`.
- Integrates with AHCI coexistence by returning `-ENODEV` when the PATA port is inactive and AHCI should own the device.

## Risks
- The “is PATA active” logic is only known for one device family; for others the driver assumes the port may be active.
- Logical port 1 is a SATA mapping in this legacy-mode view, which can be surprising if callers expect a pure-PATA controller model.
- Coexistence with AHCI depends on correctly detecting inactive legacy PATA presentation to avoid double-binding or missed functionality.

## Test/Build Signals
- Build success mainly covers the PCI registration and optional AHCI-coexistence branch.
- Runtime signals include the informational deferral message to AHCI when the PATA port is inactive and correct cable classification for the active port.
- No selftests exist; the meaningful validation matrix is device-ID specific, especially for 6145 and mixed PATA/SATA exposure.
