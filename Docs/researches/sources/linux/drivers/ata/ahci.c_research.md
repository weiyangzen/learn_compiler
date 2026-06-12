# Research: sources/linux/drivers/ata/ahci.c

## Purpose
`ahci.c` is the PCI-facing AHCI low-level driver. It binds AHCI-class SATA PCI devices, selects chipset-specific quirks through `board_ids` and the large `ahci_pci_tbl[]`, prepares `ata_port_info`, resets and initializes the host controller, wires interrupt delivery, and hands control to libata through `ahci_host_activate()`. Within the listed subset, this file is the central PCI counterpart to the platform-oriented wrappers in the other AHCI source files.

## Important APIs/Data Structures
- `ahci_pci_tbl[]`: PCI ID to board/quirk mapping. This is the main policy table for Intel, AMD, NVIDIA, Marvell, JMicron, ASMedia, and other controllers.
- `ahci_port_info[]`: per-board `ata_port_info` templates that encode `AHCI_HFLAG_*`, ATA capability bits, and reset operation overrides.
- `struct ahci_host_priv`: owned through `host->private_data`; populated with MMIO base, flags, port maps, capabilities, IRQ hooks, and optional override callbacks.
- `ahci_init_one()`: main PCI probe path.
- `ahci_pci_save_initial_config()`, `ahci_pci_reset_controller()`, `ahci_pci_init_controller()`: PCI-specific wrappers around the generic AHCI setup helpers declared in `ahci.h`.
- Reset quirks: `ahci_vt8251_hardreset()`, `ahci_p5wdh_hardreset()`, `ahci_avn_hardreset()`.
- PM hooks: `ahci_pci_device_runtime_suspend/resume()` and `ahci_pci_device_suspend/resume()`.
- IRQ helpers: `ahci_init_irq()`, `ahci_get_irq_vector()`, and the ThunderX-specific `ahci_thunderx_irq_handler()`.
- Sysfs surface: `DEVICE_ATTR_RO(remapped_nvme)` exposes Intel AHCI-remap detection.

## Control Flow
`ahci_init_one()` starts by selecting the correct BAR, enabling PCI resources, and rejecting unsupported combined-mode or disabled configurations. It allocates `ahci_host_priv`, maps controller MMIO, checks for remapped NVMe devices, and saves initial capabilities and port maps with `ahci_pci_save_initial_config()`.

From there the probe path derives runtime ATA flags from the saved AHCI capabilities, applies DMI and vendor quirks for poweroff, LPM, suspend, external-port handling, and odd controllers like MCP89 or ASUS P5W DH. It allocates the libata host, configures MSI/MSI-X or INTx, tags disabled ports with `ata_dummy_port_ops`, resets the controller with `ahci_pci_reset_controller()`, initializes the controller with `ahci_pci_init_controller()`, and finally calls `ahci_host_activate()` to register ports with libata/SCSI.

Runtime PM only disables host interrupts on suspend and re-runs reset/init on resume. System suspend also gates `ata_host_suspend()`/`ata_host_resume()`. Removal and shutdown are thin wrappers around libata PCI helpers, with sysfs cleanup for the remapped-NVMe attribute.

## Dependencies
- Linux PCI core: `pcim_enable_device()`, `pcim_request_all_regions()`, `pcim_iomap()`, `pci_alloc_irq_vectors()`, `pci_irq_vector()`, PCI config reads/writes.
- libata core: `ata_host_alloc_pinfo()`, `ata_host_suspend()`, `ata_host_resume()`, `ata_pci_remove_one()`, `ata_pci_shutdown_one()`, `ata_dummy_port_ops`.
- Generic AHCI helpers from `ahci.h`/libahci: `ahci_save_initial_config()`, `ahci_reset_controller()`, `ahci_init_controller()`, `ahci_host_activate()`, `ahci_print_info()`, `ahci_error_handler()`, `ahci_kick_engine()`, `ahci_check_ready()`.
- DMI/ACPI/platform policy layers for machine-specific workarounds.

## Integration Points
- Uses the common register and flag definitions from `ahci.h`.
- Shares the same `struct ahci_host_priv` contract that the platform drivers in this subset also use.
- Supplies `ahci_ops`, `ahci_pmp_retry_srst_ops`, and IRQ/reset expectations consumed by libata and libahci.
- Exposes quirk-driven capability shaping that indirectly affects enclosure management, LPM, FBS, PMP, and DMA behavior visible to higher libata layers.

## Risks
- The probe path is heavily quirk-driven; small changes can regress specific vendor BIOSes or controller revisions.
- Port-map masking, external-port masking, and DMI overrides change visibility of hardware ports; incorrect values can hide working ports or expose broken ones.
- IRQ-mode selection mixes MSI-X, MSI, and INTx with controller-specific fallbacks; regressions here can be silent until load or hotplug.
- DMI-based suspend/LPM decisions are fragile because they assume firmware dates and model strings remain reliable.
- The controller init sequence depends on saved capability registers being sane; the Acer workaround explicitly exists because some firmware reports bad values.

## Test/Build Signals
- Build/registration signals are `module_pci_driver(ahci_pci_driver)`, `MODULE_DEVICE_TABLE(pci, ahci_pci_tbl)`, and `MODULE_VERSION(DRV_VERSION)`.
- PM behavior is compiled under `CONFIG_PM` and `CONFIG_PM_SLEEP`; the ThunderX IRQ workaround is compiled only on `CONFIG_ARM64`.
- The file has no local selftests; its main validation signals are successful PCI probe, interrupt allocation, libata host activation, and stable suspend/resume on quirked hardware families.
