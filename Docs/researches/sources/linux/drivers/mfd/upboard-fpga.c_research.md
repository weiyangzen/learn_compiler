# Research: sources/linux/drivers/mfd/upboard-fpga.c

## Purpose
This file is the MFD core driver for the UP Board FPGA exposed through ACPI. The FPGA provides GPIO drive, LEDs, and pinmux control through a small GPIO-bitbanged register protocol; this driver creates a regmap over that protocol, validates firmware identity, exposes a firmware-version sysfs attribute, and registers child devices.

## Important APIs/Data Structures
- `upboard_fpga_read()` and `upboard_fpga_write()` implement custom regmap bus operations by toggling `clear`, `strobe`, `datain`, and `dataout` GPIOs.
- `upboard_up_regmap_config` and `upboard_up2_regmap_config` define readable/writable register ranges for UP and UP2 FPGA variants.
- `upboard_up_fpga_data` and `upboard_up2_fpga_data` carry the variant type and regmap config selected by ACPI match data.
- `upboard_fpga_gpio_init()` acquires and initializes the common GPIO descriptors.
- `upboard_fpga_get_firmware_version()` validates manufacturer ID and supported major firmware version.
- `upboard_fpga_version_show()` exposes parsed firmware version fields via sysfs.

## Control Flow
Probe allocates `struct upboard_fpga`, gets match data, initializes a custom regmap with the FPGA object as context, acquires the protocol GPIOs, enables the FPGA, reads and validates platform/firmware IDs, then registers `upboard-pinctrl` and `upboard-leds` MFD children. ACPI IDs `AANT0F01` and `AANT0F04` select UP2 and UP register maps respectively.

Regmap reads clear the transaction, send an 8-bit address with the read flag, then clock in 16 data bits from `dataout`. Writes clear the transaction, send the address, then clock out 16 data bits on `datain`.

## Dependencies
- GPIO descriptor API, regmap custom bus hooks, MFD core, ACPI/device match data, sysfs attribute groups, and bitfield helpers.
- Register definitions and `struct upboard_fpga` declarations from `<linux/mfd/upboard-fpga.h>`.
- Child drivers named `upboard-pinctrl` and `upboard-leds`.

## Integration Points
- Child drivers share the initialized `struct upboard_fpga` and regmap through device driver data and the MFD parent relationship.
- The sysfs group on the platform driver exposes `upboard_fpga_version`.
- Firmware major version gating protects child drivers from incompatible FPGA register layouts.

## Risks
- The bitbanged protocol has no explicit locking in this file; concurrent regmap users depend on regmap serialization.
- GPIO access uses non-cansleep `gpiod_set_value()`/`gpiod_get_value()`, so GPIO providers must be suitable for atomic-style access.
- Probe always registers the same two child cells for both FPGA variants; variant-specific unsupported features must be handled by children or register access tables.
- A manufacturer or firmware mismatch fails probe with `-ENODEV`, so custom firmware cannot use this driver without matching IDs.

## Test/Build Signals
- Build requires MFD, regmap, GPIO descriptor, ACPI/platform bus, and the UP Board FPGA header.
- Runtime success is visible through successful child creation and the `upboard_fpga_version` sysfs file.
- Tests should check both ACPI IDs, register read/write access tables, firmware major rejection, and child driver behavior on UP versus UP2 register ranges.
