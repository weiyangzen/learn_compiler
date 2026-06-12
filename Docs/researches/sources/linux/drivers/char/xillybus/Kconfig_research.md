# Research: sources/linux/drivers/char/xillybus/Kconfig

## Purpose
Defines the configuration surface for the Xillybus family: the shared character-device class, the PCIe/Open Firmware transport for core Xillybus, and the separate USB-based XillyUSB variant.

## Important APIs/Data Structures
- `config XILLYBUS_CLASS`: hidden support symbol for the shared `/dev` class helper.
- `config XILLYBUS`: main generic FPGA interface driver with `CRC32` and class selection.
- `config XILLYBUS_PCIE` and `config XILLYBUS_OF`: transport-specific frontends gated by PCI MSI or OF/DMA/IOMEM support.
- `config XILLYUSB`: USB transport variant that intentionally does not depend on `XILLYBUS`.

## Control Flow
There is no runtime flow. During configuration, selecting the main `XILLYBUS` option enables the shared class and allows one or both transport frontends to be built. Selecting `XILLYUSB` independently enables the USB transport and the same shared class helper. The help text documents that device files are created dynamically based on hardware-discovered capabilities.

## Dependencies
- Kconfig symbols for PCI, OF, USB, DMA, IOMEM, PCI MSI, and CRC32.
- Source files listed in the sibling `Makefile`.

## Integration Points
This file determines which of `xillybus_class.c`, `xillybus_core.c`, `xillybus_pcie.c`, `xillybus_of.c`, and `xillyusb.c` can enter the build. It also encodes the architectural split between PCIe/OF Xillybus and the separate USB implementation.

## Risks
Misstated dependencies can lead to build failures or runtime-probing code on unsupported platforms. The subtle point that XillyUSB does not depend on `XILLYBUS` is important; collapsing those symbols together would overconstrain or misbuild the USB path.

## Test/Build Signals
Signals appear during `menuconfig` and Kbuild: expected options should appear only on compatible platforms, and enabling each option should pull in the correct object files and CRC32 dependency.
