# Research: sources/linux/drivers/mfd/timberdale.c

## Purpose

This file is the PCI MFD driver for the Timberdale FPGA card. It validates FPGA firmware, configures MSI-X interrupts, selects child devices based on hardware configuration, and registers DMA, UART, I2C, GPIO, video, radio, SPI, Ethernet, ML core, and SDHCI functions.

## Important APIs/Data Structures

- `struct timberdale_device` stores mapped control registers and firmware version/config fields.
- Numerous resource arrays describe BAR-relative MMIO and IRQ resources for child IP blocks.
- Platform-data objects configure I2C board info, SPI board info, GPIO, DMA channels, video, radio, and Ethernet children.
- `timberdale_cells_bar0_cfg0` through `_cfg3` encode four BAR0 IP layouts.
- `timberdale_cells_bar1` and `_bar2` describe SDHCI devices.
- `fw_ver_show()` exposes firmware version through a sysfs attribute.
- `timb_probe()` and `timb_remove()` manage PCI lifetime.

## Control Flow

Probe allocates state, enables the PCI device, maps the control area inside BAR0, reads firmware major/minor/config registers, rejects unsupported firmware, allocates and enables the expected number of MSI-X vectors, creates the `fw_ver` sysfs file, resets FPGA PLB peripherals, rewrites board-info IRQs to MSI-X vectors, chooses 8-bit or 16-bit SPI platform data based on config, selects the BAR0 cell array from the hardware-version bits, registers BAR0 children, registers the BAR1 SDHCI child, and conditionally registers BAR2 SDHCI for hardware versions 0 and 3.

Remove removes all MFD children, removes the sysfs file, unmaps and releases the control area, disables MSI-X and PCI, and frees state.

## Dependencies

The file depends on PCI, MSI-X, MFD core, MMIO access, I2C/SPI board-info APIs, Xilinx SPI/I2C platform data, Timberdale-specific GPIO/DMA/media platform data, KS8842 Ethernet platform data, and constants from `timberdale.h`.

## Integration Points

Child platform devices receive BAR-relative resources and per-function platform data. The first MSI-X vector is passed as the parent IRQ base to `mfd_add_devices()`, while static resource IRQ numbers are remapped by MFD core relative to that base. Firmware config bits determine which child set and SPI word width are exposed.

## Risks

Global board-info and platform-data structures are modified at probe time, so multiple cards could interfere with each other's IRQ and SPI configuration. Many error paths return `-ENODEV` rather than the original error. BAR1/BAR2 registration cleanup uses `mfd_remove_devices()` broadly, but partial registration paths must be tested. Firmware support is tightly constrained to major 3 and minor at least 8.

## Test/Build Signals

Build should resolve all child platform-data headers and Timberdale constants. Runtime signals include firmware version sysfs output, successful MSI-X vector allocation, correct child set for each hardware version, SPI board selection by config bit, SDHCI registration for expected BARs, and complete cleanup after probe failure or remove.
