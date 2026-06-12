# Research: sources/linux/drivers/power/supply/axp288_fuel_gauge.c

## Purpose

This file implements the AXP288 PMIC fuel-gauge driver for Intel systems. It registers a battery power supply named `axp288_fuel_gauge` and exposes status, presence, health, voltage, OCV, capacity, capacity alert threshold, technology, and, when a usable current-sense resistor exists, charge/current properties. The driver handles AXP288 quirks for systems without batteries and systems with broken current-sense hardware.

## Important APIs and Data Structures

- `struct axp288_fg_info` stores device state: regmap, IRQs, IIO channels, battery supply, lock, cached status, design voltage, operation flags, low-capacity threshold, cache timestamp, and cached fuel-gauge/ADC readings.
- `fuel_gauge_update_registers()` refreshes PMIC and IIO data under IOSF MBI P-unit I2C exclusion and caches results for 60 seconds.
- `fuel_gauge_get_property()` implements power-supply reads, converting raw ADC and fuel-gauge values to power-supply units.
- `fuel_gauge_set_property()` supports writing `POWER_SUPPLY_PROP_CAPACITY_ALERT_MIN`.
- `fuel_gauge_thread_handler()` invalidates the cache and notifies the power-supply core on fuel-gauge interrupts.
- `axp288_fuel_gauge_read_initial_regs()` validates firmware configuration and reads static max voltage, battery presence bits, and low-capacity threshold.

## Control Flow

Probe first applies ACPI policy: if the native AXP288 drivers should not be used, it returns `-ENODEV`. It checks DMI quirks and refuses to bind on known batteryless mini-PC and compute-stick systems where the PMIC reports a false battery. It allocates state, maps platform IRQs through the parent regmap IRQ chip, manually obtains global IIO channels for charge current, discharge current, and battery voltage, and registers cleanup for those channels. It blocks P-unit I2C access, validates initial fuel-gauge configuration, registers the battery power supply, and requests threaded IRQ handlers.

The update path reads input status, reported capacity or OCV capacity depending on `no_current_sense_res`, battery voltage from IIO, OCV from a 12-bit register, and, when current sense is enabled, charge/discharge current plus 15-bit charge counter and design capacity words. Validity bits in 15-bit words are checked before values are accepted.

Status calculation reports full when VBUS is valid and capacity is 100 percent. It also treats near-full no-discharge-current states as full because the charger can stop before the fuel-gauge result reaches 100 percent. Otherwise it reports charging based on the charge-direction bit and discharging otherwise.

## Dependencies

The driver depends on AXP20x MFD regmap/IRQ data, platform devices, power-supply core, IIO consumers, ACPI quirks, DMI matching, Intel IOSF MBI access serialization, jiffies caching, and unaligned big-endian helpers. IIO channels are acquired by global channel names rather than device-managed lookup because these x86 systems lack normal device-to-channel maps.

## Integration Points

The platform id is `axp288_fuel_gauge`. Required IIO channel names are `axp288-chrg-curr`, `axp288-chrg-d-curr`, and `axp288-batt-volt`. It shares PMIC registers and ACPI policy with `axp288_charger.c`. The module parameter `no_current_sense_res` reduces the exposed property set by omitting `CHARGE_FULL`, `CHARGE_NOW`, and `CURRENT_NOW` and switches capacity source to OCV capacity. DMI quirks prevent exposing fake batteries on known batteryless systems.

## Risks

The file modifies the static `fuel_gauge_desc.num_properties` when `no_current_sense_res` is set, which is module-global state and should be treated carefully if multiple instances were ever possible. The status heuristics for full batteries depend on capacity and current behavior observed on hardware. Current and charge properties require a working sense resistor; incorrect use without one can mislead user space. Cache freshness depends on interrupts, external-power-change callbacks, and the 60-second timeout. Initial firmware configuration is mandatory because invalid design-capacity data aborts probe.

## Test and Build Signals

Build coverage requires ACPI, DMI, IOSF MBI, IIO, regmap, MFD AXP20x, and power-supply support. Probe tests should cover native-driver ACPI quirk gating, DMI no-battery matches, missing ADC/IIO deferral, invalid firmware design capacity, and IRQ request handling. Runtime tests should cover capacity validity warnings, signed current reporting, OCV and battery-voltage scaling, low-capacity threshold writes, cache invalidation from IRQs and external power changes, and `no_current_sense_res` property-list reduction.
