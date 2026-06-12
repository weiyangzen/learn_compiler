# Research: sources/linux/drivers/comedi/drivers/amplc_dio200_pci.c

## Purpose
- Implements the PCI/PCIe front-end Comedi driver for Amplicon 200-series digital-I/O boards.
- Supplies PCI-specific board descriptors, BAR selection, MMIO vs port-I/O mapping, and PCIe-specific initialization.
- Delegates subdevice creation and IRQ command semantics to `amplc_dio200_common_attach()`.

## Important APIs and Data Structures
- `enum dio200_pci_model`: internal identifiers for the supported PCI and PCIe models.
- `dio200_pci_boards[]`: board table describing subdevice layouts, BAR selection, and PCIe capabilities.
- `dio200_pcie_board_setup()`: performs the extra bridge-register write needed for PCIe interrupt generation and enables “enhanced” features.
- `dio200_pci_auto_attach()`: maps the proper BAR and hands off to the common attach helper.

## Control Flow
- PCI probe passes `id->driver_data` into `dio200_pci_auto_attach()`.
- Auto-attach resolves the board descriptor, enables PCI, chooses the board’s `mainbar`, and maps either MMIO or I/O ports.
- PCIe boards run `dio200_pcie_board_setup()`, which temporarily maps BAR0, writes `0x80` to the interrupt-enable bridge register at offset `0x50`, unmaps it, and then calls `amplc_dio200_set_enhance(dev, 1)`.
- Once resources are ready, the driver delegates to `amplc_dio200_common_attach(dev, pci_dev->irq, IRQF_SHARED)`.
- Detach is just `comedi_pci_detach`; all board-specific subdevice teardown lives in generic Comedi and the common helper.

## Dependencies
- Depends on `amplc_dio200.h` and the exported helpers from `amplc_dio200_common.c`.
- Uses Comedi PCI helpers and optional MMIO mapping helpers.
- Legacy PCI boards are conditionally available only when `CONFIG_HAS_IOPORT` is enabled.

## Integration Points
- Acts as the PCI/PCIe counterpart to the ISA front-end `amplc_dio200.c`.
- BAR layout is board-dependent: legacy PCI boards use BAR2, while PCIe boards use BAR1 for the main register space and BAR0 for bridge control during setup.
- The common attach helper receives the actual IRQ line from the PCI device and creates the runtime subdevices.

## Risks
- PCIe functionality depends on the special bridge-register enable sequence; if that changes with hardware revisions, interrupts may silently fail.
- Behavior differs materially between legacy PCI and PCIe boards because of MMIO spacing, enhanced features, and timestamp timer support.
- Legacy boards are compiled out when `CONFIG_HAS_IOPORT` is unavailable.
- Manual configuration is explicitly unsupported, so all runtime identity comes from PCI enumeration and the board table.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(dio200_pci_comedi_driver, dio200_pci_pci_driver)`.
- The source labels the driver `Status: works`.
- Successful build requires both this front-end and the exported common helper symbols.
