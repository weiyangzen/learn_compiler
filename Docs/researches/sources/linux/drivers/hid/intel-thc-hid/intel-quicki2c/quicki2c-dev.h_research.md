# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-dev.h

## Purpose
Defines QuickI2C PCI IDs, ACPI method constants, timing/capability defaults, device states, ACPI parameter structures, platform data, and the main QuickI2C device structure.

## Important APIs/data structures
Defines Intel THC QuickI2C PCI IDs for LNL/PTL/WCL/NVL platforms, HIDI2C ACPI DSD/DSM constants, I2C speed thresholds, runtime PM/LTR defaults, max RX detect sizes, `enum quicki2c_dev_state`, addressing modes, `struct quicki2c_subip_acpi_parameter`, `struct quicki2c_subip_acpi_config`, `struct quicki2c_ddata`, and `struct quicki2c_device`.

## Control flow
The state enum represents disabled, initialized, reset, enabled, and reset-in-progress phases. The main structure carries values populated during ACPI discovery, descriptor enumeration, DMA setup, HID registration, and reset wait handling.

## Dependencies
Includes Linux HID-over-I2C and workqueue headers. Forward-declares kernel and THC/HID/ACPI types.

## Integration points
Used by QuickI2C PCI, HID, and protocol files. ACPI structures map directly to methods consumed in `pci-quicki2c.c`; `struct quicki2c_device` is shared across all QuickI2C layers.

## Risks
ACPI config structure is large and assumes exact firmware buffer layout. Some macros contain spacing typos but compile as definitions. Device state is a plain enum updated from IRQ, probe, PM, and protocol paths without a dedicated lock.

## Test/build signals
Build verifies HIDI2C type availability and platform ID macros. Runtime validation occurs through ACPI resource parsing, correct I2C timing configuration, reset waits, and report buffer sizing.
