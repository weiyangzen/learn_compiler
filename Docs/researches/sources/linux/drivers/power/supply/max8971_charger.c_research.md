# Research: sources/linux/drivers/power/supply/max8971_charger.c

## Purpose

This I2C driver supports the MAX8971 charger. It exposes a USB power_supply, reports charger state and thermal health, provides writable charge/input current limits, exposes timer/top-off sysfs attributes, and can use extcon events to configure current limits for detected charger types.

## Important APIs and Data Structures

`struct max8971_data` stores the device, power_supply, optional extcon device/notifier/work, regmap, regmap fields, USB type, timer/top-off cached settings, and charger presence flag. `max8971_reg_field[]` maps status and configuration fields for charge details, thermal details, charge current, input current, top-off, and protected-register control.

Power-supply callbacks are `max8971_get_property()`, `max8971_set_property()`, and `max8971_property_is_writeable()`. Sysfs attributes are `fast_charge_timer`, `top_off_threshold_current`, and `top_off_timer`. `max8971_update_config()` unlocks protected registers, writes cached timer/top-off settings, restarts charger behavior, and relocks protection.

## Control Flow

Probe allocates state, initializes the I2C regmap and all regmap fields, registers the power_supply with the sysfs attribute group, masks AICL interrupts, requests the threaded IRQ, and optionally discovers a remote extcon through OF graph. If extcon is present, it registers a notifier and schedules initial delayed work.

The IRQ handler reads and masks interrupt state, updates charger presence from `CHG_RST`, reapplies configuration after plug/reset events, and notifies power_supply consumers. Extcon work maps charger cable types to USB type plus charge and input current limits, then writes those limits under charger protection unlock. Resume wakes the IRQ thread to refresh state.

## Dependencies

The driver depends on I2C, regmap fields, power_supply, extcon, OF graph, delayed work helpers, and PM support. Matching is through `maxim,max8971` or I2C ID `max8971`.

## Integration Points

It uses standard power_supply USB type reporting and writable current properties. Extcon integration lets a MUIC/USB detector drive charge policy. Sysfs attributes provide compatibility-style controls for timers and top-off thresholds.

## Risks

`max8971_get_online()` depends on both cached `present` and an inverted `CHG` status bit, so stale presence can affect online reporting until an IRQ/resume refresh occurs. Extcon absence is allowed, leaving USB type unknown and charge limits not policy-managed. The IRQ handler masks AICL but does not visibly unmask it later in this file. Setter helpers clamp rather than reject out-of-range current values.

## Test and Build Signals

Build requires extcon and regmap-field support. Runtime validation should cover power_supply registration and sysfs attributes, IRQ-triggered presence updates, resume refresh, extcon mappings for SDP/DCP/CDP/fast/slow, protected-register unlock/relock, and current/timer property round-trips.
