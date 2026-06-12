# Research: sources/linux/drivers/net/ethernet/cadence/macb_pci.c

## Purpose

`macb_pci.c` is a small PCI wrapper for Cadence GEM/MACB hardware. It binds to a Cadence PCI device, creates fixed-rate clocks, translates PCI BAR/IRQ resources into platform resources, and registers a platform device named `macb` so the core driver in `macb_main.c` handles the actual Ethernet controller.

## Important APIs/Data Structures

- `PCI_DRIVER_NAME` is `macb_pci`; `PLAT_DRIVER_NAME` is `macb`.
- `PCI_DEVICE_ID_CDNS_MACB` is the supported Cadence PCI device ID (`0xe007`).
- `GEM_PCLK_RATE` and `GEM_HCLK_RATE` create fixed 50 MHz `pclk` and `hclk` clocks.
- `macb_probe(struct pci_dev *pdev, const struct pci_device_id *id)` enables the PCI device, creates resources and clocks, and registers a platform device.
- `macb_remove(struct pci_dev *pdev)` unregisters the platform device and fixed clocks.
- `struct macb_platform_data` from `macb.h` carries the two clock pointers into `macb_main.c`.
- `dev_id_table` and `struct pci_driver macb_pci_driver` provide PCI matching and module registration.

## Control Flow

Probe starts with `pcim_enable_device()` and `pci_set_master()`. It builds two platform resources: BAR0 as `IORESOURCE_MEM` and vector 0 as `IORESOURCE_IRQ`. It registers fixed-rate `pclk` and `hclk`, stores them in `struct macb_platform_data`, and fills a `platform_device_info` with parent device, firmware node, resource array, platform data, and DMA mask. `platform_device_register_full()` then creates a child platform device named `macb`; if successful, it is stored with `pci_set_drvdata()`. Remove reverses that sequence by retrieving the platform device, extracting the clock pointers from platform data, unregistering the child device, and unregistering both fixed clocks.

## Dependencies

The wrapper depends on PCI core APIs, platform-device registration, common clock provider APIs, and the core MACB platform driver being available under the platform name `macb`. It also depends on resource 0 being MMIO and IRQ vector 0 being usable. The Kconfig dependency `MACB && PCI` ensures the platform driver and PCI framework are selected.

## Integration Points

The most important integration point is the platform-device handoff. The PCI wrapper does not implement netdev operations; it supplies enough resources and clocks for `macb_probe()` in `macb_main.c` to run as if firmware had described a platform MACB/GEM instance. It passes `pdev->dev.fwnode` through, allowing firmware properties associated with the PCI device to be visible to the platform child.

## Risks

The wrapper assumes fixed 50 MHz clocks, so hardware needing different clock rates requires changes here or firmware-provided clock handling. `res[1].start` uses `pci_irq_vector(pdev, 0)` without explicit vector allocation in this file; the surrounding PCI environment must make that vector valid. Any mismatch between platform resource layout and what `macb_main.c` expects will cause probe failure. Error paths must unregister already-created fixed clocks, which this file handles through labeled cleanup.

## Test/Build Signals

Build signals include successful `CONFIG_MACB_PCI` compilation and module metadata exposing the Cadence PCI ID table. Runtime probe should log the EMAC physical base address, then the child `macb` platform driver should register a netdev. Remove/unbind testing should show the platform device and both fixed clocks are released without leaks or use-after-free reports.
