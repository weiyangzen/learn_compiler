# Research: sources/linux/drivers/spi/spi-amd.h

## Purpose
This header defines the shared private AMD SPI controller types used by the platform/common driver and the PCI wrapper.

## Important APIs/Data Structures
- `enum amd_spi_versions` defines `AMD_SPI_V1`, `AMD_SPI_V2`, and `AMD_HID2_SPI`.
- `struct amd_spi` stores the MMIO base, coherent DMA physical and virtual addresses, controller version, and cached speed.
- `amd_spi_probe_common()` is declared so wrappers can delegate SPI controller setup.

## Control Flow
The header contains no runtime control flow. It provides the ABI between `spi-amd.c` and `spi-amd-pci.c`.

## Dependencies
It relies on kernel types for `void __iomem *`, `dma_addr_t`, `struct device`, and `struct spi_controller` via the including C files and kernel headers.

## Integration Points
`spi-amd.c` owns the implementation of the shared probe and all transfer logic. `spi-amd-pci.c` fills `struct amd_spi` discovery fields, chooses `AMD_HID2_SPI`, sets a bus number, and calls the common probe.

## Risks
Changing enum values can affect ACPI match data casting in `spi-amd.c`. Adding fields requires checking both allocation users because `devm_spi_alloc_host()` sizes private storage from this struct. The header intentionally does not expose transfer internals beyond common probe.

## Test/Build Signals
Both AMD C files must compile against this header. A missing declaration mismatch would show as compile errors around `amd_spi_probe_common()` or private data access.
