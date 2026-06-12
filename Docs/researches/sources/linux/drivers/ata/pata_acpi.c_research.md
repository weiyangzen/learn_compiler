# Research: sources/linux/drivers/ata/pata_acpi.c

## Purpose
`pata_acpi.c` is a PCI libata driver that defers much of parallel ATA mode programming to ACPI timing methods. Its main job is to discover which transfer modes ACPI will actually program, keep libata's mode negotiation inside those limits, and switch timings when a non-independent-mastering channel changes active device.

## Important APIs and data structures
- `struct pata_acpi` caches the ACPI timing block (`ata_acpi_gtm`), the last active device, and per-device transfer masks discovered from ACPI.
- `pacpi_pre_reset()` requires an ACPI handle and loads GTM data before normal `ata_sff_prereset()`.
- `pacpi_discover_modes()` and `pacpi_mode_filter()` convert ACPI GTM results into libata transfer masks.
- `pacpi_set_piomode()` and `pacpi_set_dmamode()` rewrite ACPI STM/GTM state rather than programming PCI timing registers directly.
- `pacpi_qc_issue()` is the key fast-path hook: when the controller does not independently time master/slave devices, it reloads timings before dispatching the queued command.
- `pacpi_ops` inherits `ata_bmdma_port_ops`; `pacpi_init_one()` registers the PCI IDE function through `ata_pci_bmdma_init_one()`.

## Control flow
1. PCI probe enters `pacpi_init_one()`, builds one `ata_port_info`, handles an ATI-specific enable path, then hands the device to libata PCI BMDMA setup.
2. During port startup, `pacpi_port_start()` allocates `struct pata_acpi`, verifies ACPI presence, and precomputes transfer masks for both possible devices.
3. Reset uses `pacpi_pre_reset()` to refresh ACPI timing data and falls back to standard SFF prereset logic.
4. Mode negotiation calls `pacpi_mode_filter()`, so libata only offers modes that ACPI probing claimed to support.
5. Command issue goes through `pacpi_qc_issue()`, which conditionally replays `pacpi_set_piomode()` and `pacpi_set_dmamode()` before `ata_bmdma_qc_issue()`.

## Dependencies
The driver depends on PCI enumeration, ACPI helpers (`ata_acpi_gtm`, `ata_acpi_stm`, `ata_acpi_gtm_xfermask`), and the generic libata BMDMA/SFF machinery. It also relies on `ata_timing_find_mode()` to translate selected PIO/DMA modes into ACPI timing fields.

## Integration points
The main integration is with libata's port-ops table and ACPI timing interface rather than chipset-specific PCI registers. Power management is inherited from standard ATA PCI suspend/resume helpers through `pacpi_pci_driver`. Generic IDE-class PCI matching means it can bind broadly to PCI IDE functions that expose usable ACPI timing methods.

## Risks
The design assumes ACPI GTM/STM methods are present and truthful; missing or incorrect firmware blocks the driver or mislimits performance. `pacpi_qc_issue()` must keep master/slave timing switches coherent on shared-timing channels, so stale `last` tracking or broken ACPI writes could cause intermittent data issues. The code also assumes ACPI-discovered masks are stable enough to cache at port start.

## Test/build signals
Build signals are straightforward: a single `module_pci_driver()`, standard libata host template, and no custom PM code. Debuggability is limited to libata/common logging; there are no self-tests in the file. Resume coverage is delegated to generic ATA PCI helpers, so regressions would mainly surface through probe, reset, mode negotiation, and mixed-device command issue paths.
