# Research: sources/linux/drivers/power/supply/bq25890_charger.c

## Purpose
This file implements the Linux power-supply driver for TI BQ25890-family switching chargers, including BQ25890, BQ25892, BQ25895, and BQ25896. It exposes charger state, current and voltage limits, ADC readings, health, and online control through the power-supply class, and also provides optional USB OTG VBUS and VSYS regulator integration.

## Important APIs/Data Structures
The main per-device object is `struct bq25890_device`, which holds the I2C client, regmap, regmap fields, cached `struct bq25890_state`, firmware-derived `struct bq25890_init_data`, power-supply descriptor, regulator hooks, IRQ state, USB notifier state, secondary-charger pointer, and Pump Express work.

Register access is centralized through the `enum bq25890_fields` table and `bq25890_field_read()` / `bq25890_field_write()`. Value conversion uses `enum bq25890_table_ids`, lookup tables, and range descriptors via `bq25890_find_idx()` and `bq25890_find_val()`. Public kernel integration is through `bq25890_probe()`, `bq25890_remove()`, `bq25890_shutdown()`, `bq25890_suspend()`, `bq25890_resume()`, the `bq25890_power_supply_desc`, regulator descriptors `bq25890_vbus_desc` / `bq25890_vsys_desc`, and `module_i2c_driver(bq25890_driver)`.

## Control Flow
Probe allocates device state, initializes regmap and regmap fields, detects the chip version from part and revision fields, parses firmware properties, initializes hardware, resolves an IRQ, registers optional regulators, registers a power-supply instance, requests a threaded falling-edge IRQ, and optionally registers a USB PHY notifier for OTG events.

Hardware initialization either resets the chip or preserves firmware configuration with `linux,skip-reset`, disables the watchdog, writes or reads initial current and voltage settings, caches charger state, and enables continuous ADC conversion only while the charger is online and not forced into HiZ. Property reads refresh cached state by calling the IRQ state path, optionally trigger a one-shot ADC conversion for offline ADC properties, and translate raw register fields into power-supply values. Property writes update charge current, regulation voltage, input current limit, or HiZ/online state.

Interrupt handling reads status and fault fields, compares them with the cached state, restores user-forced HiZ after cable replug, toggles ADC conversion rate as online state changes, updates the cache, and emits `power_supply_changed()`. Pump Express work temporarily disables a secondary charger, sends voltage-increase pulses until the VBUS target is approached, then restores the secondary charger.

## Dependencies
The file depends on I2C, regmap, regmap fields, power-supply core, GPIO descriptors for IRQ lookup, threaded IRQs, regulator framework, USB PHY notifier support, firmware/device properties, ACPI/OF matching, delayed work, and Linux PM sleep callbacks.

## Integration Points
The power-supply device supplies `main-battery` and accepts supplier notifications through `external_power_changed`, especially for BQ25892 USB type based input-current selection. Optional `linux,secondary-charger-name` links this charger to another power supply for shared input current, OTG boost isolation, and Pump Express sequencing. Optional regulator registration exposes `usb_otg_vbus` and `vsys`. USB ID events can switch OTG mode through the USB PHY notifier.

## Risks
Conversion tables encode hardware limits and steps; mistakes create incorrect current or voltage programming. HiZ state is not retained by the chip across replug, so the software cache and IRQ path must stay coherent. Pump Express sequencing manipulates a secondary charger and VBUS voltage with multi-second delays, so error paths must leave PUMPX disabled and avoid trapping the peer charger offline. Property reads can trigger ADC conversions while holding cached state, making timing and timeout behavior visible to userspace. Reset skipping trusts firmware defaults and can preserve unsafe settings if board firmware is wrong.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_POWER_SUPPLY`, `CONFIG_I2C`, optional `CONFIG_REGULATOR`, optional ACPI, and matching OF/ACPI/I2C tables. Runtime signals are successful chip ID detection, required DT property parsing unless read-back mode is enabled, power-supply registration under a unique `bq25890-charger-N` name, IRQ-driven `power_supply_changed()` events on plug/fault changes, correct sysfs read/write behavior for charge and input limits, regulator enable/disable of OTG VBUS, suspend/resume ADC rate changes, and Pump Express logs only when a DCP supplier and maximum VBUS property are present.
