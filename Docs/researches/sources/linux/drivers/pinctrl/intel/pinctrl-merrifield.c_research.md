# Research: sources/linux/drivers/pinctrl/intel/pinctrl-merrifield.c

## Purpose

This file describes Intel Merrifield SoC pinctrl data for the Tangier pinctrl core. It provides pin descriptors, mux groups/functions, and Tangier family ranges, then registers a platform driver using `devm_tng_pinctrl_probe`.

## Important APIs/Data Structures

- `mrfld_pins` defines 233 pins organized by comments into Tangier-style families such as ULPI, eMMC, SDIO, HSI, SSP Audio, GP SSP, I2C, UART, GPIO South, Camera Sideband, Clock, MSIC, Keyboard, GPIO North, and PTI.
- `mrfld_groups` defines mux groups for SDIO, I2S2, SPI5, UART0-2, and PWM0-3 using `PIN_GROUP()` from the Intel header.
- `mrfld_functions` maps function names to those groups with `FUNCTION()`.
- `mrfld_families` defines `TNG_FAMILY()` ranges, with I2C and MSIC marked protected by `TNG_FAMILY_PROTECTED()`.
- `mrfld_soc_data` is a `struct tng_pinctrl`, not `struct intel_pinctrl_soc_data`.
- ACPI HID `INTC1002` maps to `mrfld_soc_data`.

## Control Flow

At `subsys_initcall()`, the driver registers `mrfld_pinctrl_driver`. Probe is `devm_tng_pinctrl_probe`, which belongs to the Tangier core and consumes the `tng_pinctrl` descriptor from ACPI match data. This file has no local register-access control flow.

## Dependencies

The file depends on both `pinctrl-intel.h` for group/function helper macros and `pinctrl-tangier.h` for Tangier family and probe definitions. Runtime behavior comes from the Tangier pinctrl implementation, not `pinctrl-intel.c`. It imports namespace `PINCTRL_TANGIER`.

## Integration Points

Merrifield integrates with firmware through ACPI HID `INTC1002`. Pin consumers can use the named functions in `mrfld_functions`. Tangier family ranges define how the core groups pins for register access and protection. Protected families signal regions that the Tangier core should treat specially.

## Risks

Because this driver mixes Intel group/function macros with Tangier core data structures, changes must preserve compatibility with both headers. Family boundaries are critical for Tangier register addressing; the protected I2C/MSIC ranges are especially sensitive. Mux group pin lists must match the pin descriptor numbering exactly. There is no PM pointer in the platform driver, so suspend/resume behavior depends entirely on the Tangier core or platform defaults.

## Test/Build Signals

Build should confirm `PINCTRL_TANGIER` namespace imports and that `devm_tng_pinctrl_probe` accepts the descriptor. Runtime validation should bind `INTC1002`, expose 233 pins, verify protected families are honored, and exercise named mux functions for SDIO, I2S2, SPI5, UARTs, and PWMs.
