# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/Makefile

## Purpose
This Makefile composes the MIPI I3C Host Controller Interface driver and optional PCI transport support.

## Important APIs/Data Structures
- `obj-$(CONFIG_MIPI_I3C_HCI) += mipi-i3c-hci.o` builds the HCI core module/object.
- `mipi-i3c-hci-y` combines `core.o`, `ext_caps.o`, `pio.o`, `dma.o`, command helpers, DAT/DCT helpers, and quirk handling.
- `obj-$(CONFIG_MIPI_I3C_HCI_PCI) += mipi-i3c-hci-pci.o` builds PCI glue separately.

## Control Flow
There is no runtime flow in the Makefile. Build-time composition links the listed HCI implementation objects into `mipi-i3c-hci.o` when HCI is enabled and optionally builds the PCI binding object when PCI support is selected.

## Dependencies
- Driven by `CONFIG_MIPI_I3C_HCI` and `CONFIG_MIPI_I3C_HCI_PCI` from the master Kconfig.
- The PCI object additionally depends on the Kconfig PCI and MFD core requirements.

## Integration Points
- The parent master Makefile descends into this directory for `CONFIG_MIPI_I3C_HCI`.
- Separating PCI glue lets the same HCI core support non-PCI instantiations.

## Risks
- Missing an object in `mipi-i3c-hci-y` can break core HCI features such as DMA, PIO, command versions, DAT/DCT handling, or quirks.
- PCI glue can build only when the HCI core is selected.

## Test/Build Signals
- Build `CONFIG_MIPI_I3C_HCI=y/m` and confirm all core component objects link into `mipi-i3c-hci.o`.
- Build `CONFIG_MIPI_I3C_HCI_PCI=y/m` with PCI enabled to verify the separate PCI object.
