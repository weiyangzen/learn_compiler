# Research: sources/linux/drivers/ata/pata_netcell.c

## Purpose
- Adds support for Netcell “PATA RAID” hardware, which appears to rely heavily on onboard firmware for actual timing/mode management.
- Keeps the driver intentionally thin, only correcting identify-data validity bits that firmware forgets to set.

## Important APIs and Data Structures
- `netcell_read_id()` wraps `ata_do_dev_read_id()` and forces word 85-87 validity (`ATA_ID_CSF_DEFAULT`) on success.
- `netcell_ops` inherits generic BMDMA behavior and only customizes cable detection and identify handling.
- `netcell_init_one()` enables the PCI device, clears simplex mode if necessary, and hands host setup to generic libata PCI helpers.

## Control Flow
- The PCI driver enters `netcell_init_one()` on probe, logs the version, enables the device, clears the simplex restriction with `ata_pci_bmdma_clear_simplex()`, and calls `ata_pci_bmdma_init_one()`.
- After standard libata discovery, identify reads pass through `netcell_read_id()`, which patches the returned data so the rest of libata interprets firmware-managed devices correctly.
- Remove and PM paths are fully generic libata PCI helpers.

## Dependencies
- Depends on PCI and generic libata BMDMA infrastructure.
- Assumes firmware already configured timings and transfer behavior, so there are no controller-side timing callbacks in the file.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)`, `ata_pci_bmdma_init_one()`, and a custom `read_id` hook.
- Cable detect is fixed to `ata_cable_80wire`, reflecting the board-level assumption that these adapters use an 80-wire path.

## Risks
- Because the driver relies on firmware for most hardware policy, misreported or partially initialized firmware state can only be corrected in small ways from the OS side.
- The comment notes “UDMA 133” while the mask is `ATA_UDMA5`; understanding effective capability requires following libata mask semantics and firmware behavior together.
- The identify fixup is narrow; other firmware omissions would need separate workarounds.

## Test/Build Signals
- Build success is largely just PCI/libata integration.
- Runtime signals include version logging and successful identify completion without libata rejecting missing validity bits.
- There are no file-local tests; real validation is successful enumeration and transfer operation on firmware-managed Netcell hardware.
