# Research: sources/linux/drivers/ata/ahci_qoriq.c

## Purpose
`ahci_qoriq.c` is the Freescale/NXP QorIQ AHCI platform driver for multiple Layerscape SoCs. It programs SoC-specific PHY registers, manages optional ECC-disabling side effects, and implements a hardreset workaround for the LS1021A erratum that resets port registers during device-detection initialization.

## Important APIs/Data Structures
- `enum ahci_qoriq_type`: identifies the supported SoCs from LS1021A through LX2160A.
- `struct ahci_qoriq_priv`: stores SoC type, MMIO base alias, optional ECC register mapping, and DMA-coherency state.
- `ahci_qoriq_hardreset()`: LS1021A-aware hardreset that saves/restores `PxCMD` and `PxIS` around `sata_link_hardreset()`.
- `ahci_qoriq_phy_init()`: SoC switch that writes PHY timing registers and, on some parts, disables ECC through a sideband register the first time any instance runs.
- `ecc_initialized`: static cross-instance guard preventing repeated ECC programming.

## Control Flow
Probe gets generic AHCI resources, resolves SoC type from OF or ACPI, allocates private state, optionally maps the `sata-ecc` resource when global ECC disabling has not yet been done, notes whether DMA is coherent, enables generic resources, stores the private data in `hpriv`, programs PHY/ECC state through `ahci_qoriq_phy_init()`, and activates the host.

Hardreset is the key runtime quirk. It stops the engine, optionally snapshots `PORT_CMD` and `PORT_IRQ_STAT` for LS1021A, performs hardreset, restores those registers if the erratum path is active, restarts the engine, and classifies the device if the link is online. Resume repeats generic resource enable, reruns `ahci_qoriq_phy_init()`, and then resumes the host.

## Dependencies
- Generic AHCI platform framework and common AHCI ops.
- OF and ACPI match tables.
- Optional sideband MMIO resource `sata-ecc`.
- DMA attribute inspection via `device_get_dma_attr()`.

## Integration Points
- Overrides only `.reset.hardreset` in a custom `ata_port_operations` table while inheriting the normal AHCI command path.
- The static `ecc_initialized` variable means multiple controllers share a one-time side effect across instances.
- Coherent DMA detection changes whether the AXI cache-control register is programmed.

## Risks
- Global `ecc_initialized` introduces ordering sensitivity across multiple controller instances.
- The LS1021A hardreset workaround relies on preserving specific registers across a controller behavior that is described as erroneous; if the erratum signature changes, this fix could become incomplete.
- The PHY init switch mixes per-SoC ECC behavior and per-SoC timing values; adding a new SoC variant incorrectly would be easy.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_qoriq_driver)`, the OF table, and the ACPI table containing `NXP0004`.
- PM is explicit through `SIMPLE_DEV_PM_OPS(ahci_qoriq_pm_ops, ...)`.
- Runtime validation is successful ECC-sideband programming, stable hardreset on LS1021A, and correct host resume after PHY reinitialization.
