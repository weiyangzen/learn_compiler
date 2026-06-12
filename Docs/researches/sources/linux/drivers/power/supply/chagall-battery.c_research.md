# Research: sources/linux/drivers/power/supply/chagall-battery.c

## Purpose
This file implements an I2C fuel-gauge and LED helper driver for the Pegatron Chagall embedded controller. It exposes EC battery registers as a Linux battery power supply and registers two one-bit LEDs for amber charging and white full indicators.

## Important APIs/Data Structures
`struct chagall_battery_data` holds the regmap, amber and white `led_classdev` objects, registered battery power supply, delayed poll work, and last cached state. Register constants define LED controls and 16-bit battery data registers for temperature, voltage, current, capacity, charging current/voltage, status, remaining capacity, and full capacity.

The power-supply interface is `chagall_battery_desc` with `chagall_battery_get_property()` and `external_power_changed = power_supply_changed`. LED callbacks write brightness to `CHAGALL_REG_LED_AMBER` or `CHAGALL_REG_LED_WHITE`. Probe is registered through `module_i2c_driver(chagall_battery_driver)`.

## Control Flow
Probe allocates state, initializes an 8-bit little-endian regmap, registers the battery power supply, configures and registers the amber and white LEDs with default triggers, turns both LEDs off, creates autocancel delayed work, and schedules the first poll after five seconds.

Property reads either report `PRESENT = 1` or bulk-read the two-byte register associated with the requested property. Temperature is converted from decidegree Kelvin to decidegree Celsius, electrical and charge quantities are scaled by 1000, and status bits are mapped to FULL, DISCHARGING, or CHARGING. The poll worker reads status, maps it to a power-supply state, emits `power_supply_changed()` on state transitions, and reschedules itself. Suspend cancels polling; resume restarts it.

## Dependencies
The driver depends on I2C, regmap, power-supply core, LED class devices, devm delayed-work helpers, OF matching, and delayed work scheduling.

## Integration Points
The OF compatible is `pegatron,chagall-ec`. Battery properties are exposed under the `chagall-battery` power supply. LED names and triggers, `power::amber` with `chagall-battery-charging` and `power::white` with `chagall-battery-full`, integrate the EC LEDs with the LED subsystem.

## Risks
The driver assumes battery data registers are two consecutive little-endian bytes and that the EC always reports a present battery. Status mapping ignores the full-discharged bit and treats any non-full, non-discharging status as charging. LED writes ignore regmap errors in brightness callbacks. Polling only notifies on status changes, while other battery values change silently until userspace reads them. The property-offset array is indexed by `enum power_supply_property`, so unsupported enum values must remain guarded by bounds and zero-offset checks.

## Test/Build Signals
Build signals are successful compilation with I2C, regmap, LEDS_CLASS, and power-supply support. Runtime signals include regmap initialization, registration of `chagall-battery`, LED class devices with default triggers, successful two-byte reads for all listed properties, five-second polling with `power_supply_changed()` on status transitions, and suspend/resume canceling and restarting delayed work.
