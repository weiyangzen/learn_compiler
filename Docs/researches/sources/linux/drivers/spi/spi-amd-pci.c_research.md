# Research: sources/linux/drivers/spi/spi-amd-pci.c

## Purpose
This file is the PCI wrapper for AMD HID2 SPI hardware behind the AMD LPC bridge. It maps the controller register window discovered from PCI config space and delegates controller registration to the common AMD SPI implementation.

## Important APIs/Data Structures
- `pci_spi_ids` matches AMD PCI device ID `0x1682`.
- `amd_spi_pci_probe()` allocates `struct spi_controller` with `struct amd_spi` private data.
- PCI config register `0xA0`, mask `~0xFF`, BAR offset `0x2000`, and size `0x200` define the HID2 SPI MMIO window.
- `AMD_HID2_SPI` selects the HID2 behavior in shared code.

## Control Flow
Probe allocates a SPI host, reads the LPC SPI base address from PCI config space, masks and offsets it to the HID2 register window, maps it with `devm_ioremap()`, sets controller version and bus number, and calls `amd_spi_probe_common()`.

## Dependencies
The wrapper depends on PCI, the SPI controller API, and `spi-amd.h`. Kbuild compiles it together with `spi-amd.o` under `CONFIG_SPI_AMD`.

## Integration Points
All actual transfer and `spi-mem` behavior comes from `amd_spi_probe_common()` and the shared AMD code. This wrapper contributes PCI discovery and register mapping only.

## Risks
The mapping uses a physical address from PCI config space rather than a requested PCI BAR resource in this file. Wrong base values or firmware reservations could cause failed mapping or unsafe access. It fixes `host->bus_num = 2`, which is a platform policy embedded in the wrapper.

## Test/Build Signals
Build requires PCI and shared AMD SPI code. Runtime probe should show a non-null remapped address in debug logs and then successful SPI controller registration. Failure signals are `-ENOMEM` from allocation/mapping or errors returned by common probe, especially HID2 DMA buffer setup.
