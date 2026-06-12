# Research: sources/linux/drivers/mfd/intel-lpss-acpi.c

## Purpose
This file is the ACPI transport front end for Intel LPSS controllers. It matches ACPI IDs for SPI, I2C, and UART LPSS instances, attaches per-platform clock and software-node properties, and delegates actual device setup to the shared LPSS core.

## Important APIs/Data Structures
The central data is the `intel_lpss_acpi_ids` table, whose `driver_data` points to `struct intel_lpss_platform_info` instances. Those info blocks carry clock rates, optional clock connection IDs, and software nodes for child-controller properties such as `intel,spi-pxa2xx-type`, I2C timing parameters, and DesignWare UART register layout.

## Control Flow
`intel_lpss_acpi_probe()` gets ACPI match data, duplicates it with `devm_kmemdup()`, fills `mem` and `irq` from platform resources, calls `intel_lpss_probe()`, and then enables runtime PM. Removal calls `intel_lpss_remove()` and disables runtime PM.

## Dependencies
It depends on platform-device ACPI matching, Linux property/software-node APIs, runtime PM, and the exported `INTEL_LPSS` namespace from `intel-lpss.c`.

## Integration Points
The file integrates ACPI-enumerated LPSS devices with MFD-created child drivers (`i2c_designware`, `pxa2xx-spi`, and `dw-apb-uart`) through the shared core.

## Risks
Incorrect ACPI ID-to-info mapping can assign wrong clock rates or child properties. Probe relies on `intel_lpss_probe()` to validate missing memory and IRQ resources.

## Test/Build Signals
Build requires the ACPI LPSS driver and the core LPSS object. Runtime signals include successful platform probe, child device creation, and runtime PM enablement without resource or IRQ errors.
