# Research: sources/linux/drivers/pinctrl/intel/pinctrl-moorefield.c

## Purpose

This file describes Intel Moorefield SoC pinctrl data for the Tangier pinctrl core. It is mostly a pin and family-range descriptor with ACPI/platform driver glue.

## Important APIs/Data Structures

- `mofld_pins` defines 251 pins organized into functional families such as ULPI, eMMC, SDIO, HSI, SSP Audio, GP SSP, I2C, UART, GPIO South, Camera Sideband, Clock, PMIC, Keyboard, GPIO North, and PTI.
- `mofld_families` maps contiguous pin ranges into `TNG_FAMILY()` entries.
- `mofld_soc_data` is a `struct tng_pinctrl` containing pins and families only.
- ACPI HID `INTC1003` maps to `mofld_soc_data`.
- The platform driver uses `devm_tng_pinctrl_probe`.

## Control Flow

At subsystem init, `mofld_pinctrl_init()` registers the platform driver. Probe is handled entirely by the Tangier core through `devm_tng_pinctrl_probe`, using the `tng_pinctrl` descriptor from ACPI match data. Module exit unregisters the driver.

## Dependencies

The file depends on `pinctrl-tangier.h`, standard platform-driver and ACPI matching infrastructure, and the `PINCTRL_TANGIER` namespace. It does not include or use `pinctrl-intel.h`.

## Integration Points

Moorefield integrates with firmware through ACPI HID `INTC1003` and with the Tangier core through `struct tng_pinctrl`. Unlike Merrifield, this descriptor does not provide named pin groups/functions, so integration is primarily pin and family based.

## Risks

Family range correctness is the key risk because Tangier register addressing and protection behavior depend on those ranges. Some pin names and physical GPIO labels repeat across functional families, so consumers must rely on pin numbers as well as names. The absence of mux group/function data means consumers expecting named functions from Moorefield will not find them. Early `subsys_initcall()` registration means probe ordering can affect dependent devices.

## Test/Build Signals

Build should ensure `PINCTRL_TANGIER` symbols are available and the ACPI table for `INTC1003` is emitted. Runtime checks should bind the device, expose 251 pins, verify family ranges cover the expected pins without gaps relevant to the core, and confirm basic Tangier pinctrl/GPIO behavior through the shared Tangier implementation.
