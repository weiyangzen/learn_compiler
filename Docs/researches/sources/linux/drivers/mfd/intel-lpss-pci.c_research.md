# Research: sources/linux/drivers/mfd/intel-lpss-pci.c

## Purpose
This file is the PCI front end for Intel LPSS controllers across many Intel SoC generations. It maps PCI device IDs to LPSS clock/property descriptions, applies board-specific quirks, allocates PCI IRQs, and hands each controller to the common LPSS MFD core.

## Important APIs/Data Structures
The `intel_lpss_pci_ids` table maps PCI IDs to `struct intel_lpss_platform_info` records for SPT, BXT, APL, GLK, CNL, EHL, TGL and later variants. `quirk_ids` applies `QUIRK_IGNORE_RESOURCE_CONFLICTS` for Surface I2C4 devices and `QUIRK_CLOCK_DIVIDER_UNITY` for a Dell XPS SPI clock-divider issue.

## Control Flow
`intel_lpss_pci_probe()` enables the PCI function, allocates one IRQ vector, duplicates the matched platform info, fills BAR0 and vector data, applies matching quirks, disables D3cold delay, enables bus mastering and MWI, calls `intel_lpss_probe()`, and then allows runtime PM. Remove forbids runtime PM, synchronously resumes the device, and removes LPSS children through the core.

## Dependencies
It depends on PCI core APIs, runtime PM, software nodes, `pxa2xx_ssp` type constants, and the exported `INTEL_LPSS` core.

## Integration Points
The file feeds PCI resources into `intel-lpss.c`, which creates iDMA and controller child devices. Its software-node properties are consumed by SPI, I2C, and UART child drivers.

## Risks
The huge ID table is easy to regress when adding platforms. Wrong clock rates or SSP type properties can silently break child drivers. Quirk matching is subsystem-specific and must remain narrow.

## Test/Build Signals
Build signals include successful PCI module compilation with `MODULE_DEVICE_TABLE(pci, ...)`. Runtime validation is PCI probe success, a single IRQ vector, LPSS child devices appearing, and runtime suspend/resume working.
