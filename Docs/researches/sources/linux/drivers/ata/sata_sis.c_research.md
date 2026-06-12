# Research: sources/linux/drivers/ata/sata_sis.c

## Purpose

`sata_sis.c` is the libata PCI driver for Silicon Integrated Systems SATA controllers. Its main job is deciding where the controller exposes SATA SCR registers, handling mixed SATA/PATA controller modes, and preparing a libata BMDMA host for the detected chipset layout.

## Important APIs And Data Structures

- `sis_ops` inherits generic BMDMA behavior and overrides only `scr_read` and `scr_write`.
- `sis_port_info` defines the standard SATA capability profile used unless the port is replaced with `sis_info133_for_sata` from the PATA driver.
- `get_scr_cfg_addr()` computes per-port, per-PMP SCR locations in PCI configuration space for chipsets that do not expose SCRs in MMIO/IO space.
- `sis_scr_cfg_read()`/`sis_scr_cfg_write()` and `sis_scr_read()`/`sis_scr_write()` abstract the dual access model.
- `sis_init_one()` contains the chipset-detection logic for combined SATA/PATA modes, slave-link enablement, and alternate BAR-based SCR mapping.

## Control Flow

1. `sis_init_one()` prints the version, enables the PCI device, inspects `SIS_GENCTL` to decide whether SCRs live in I/O space or PCI config space, and forces config-space access if the declared BAR is unusable.
2. It then reads chipset-specific mode registers like `SIS_PMR` and device-specific config words to determine combined mode, pure SATA mode, or cases where ports should be delegated to the PATA implementation via `sis_info133_for_sata`.
3. `ata_pci_bmdma_prepare_host()` builds the libata host, after which SATA ports that also support slave devices get `ata_slave_link_init()`.
4. If SCRs are genuinely I/O mapped, `pcim_iomap_regions()` maps BAR5 and assigns `scr_addr` for each port; otherwise all SCR access goes through PCI config space helpers.
5. The host is finally activated with standard `ata_bmdma_interrupt`.

## Dependencies

- Depends on libata BMDMA helpers and PCI host setup.
- Shares integration with `pata_sis.c` via the declaration in `sis.h`.
- Uses chipset-specific PCI config registers to infer topology and SCR mapping.

## Integration Points

- Mixed-mode SiS chips may instantiate one or more ports using the PATA port info from `pata_sis.c`, so this driver is tightly coupled to the older IDE/PATA path.
- SCR access strategy is chosen dynamically and is visible to libata EH and link-management logic.
- Some controller modes require `ATA_FLAG_SLAVE_POSS`, enabling slave-link handling on nominally SATA-oriented ports.

## Risks

- Controller mode detection is entirely register-driven and chipset-specific; a wrong branch can wire the wrong port personality into libata.
- Config-space SCR access omits `SCR_ERROR` support in one path, which constrains generic SATA error handling expectations.
- The combined-mode cases are legacy and brittle because they span two drivers and multiple chipset revisions.

## Test/Build Signals

- Built as a PCI SATA driver under `drivers/ata`.
- Validation should include at least one pure-SATA and one combined SATA/PATA configuration, plus host activation with and without mapped SCR BAR resources.
- Useful runtime evidence is the driver's chipset-mode log messages and successful libata probing on both ports.
