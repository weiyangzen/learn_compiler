# Research: sources/linux/drivers/acpi/sbs.c

## Purpose
This file implements the ACPI Smart Battery System driver. It talks to the SBS SMBus host controller, exposes charger and battery state through the power-supply framework, caches battery reads, and reacts to SBS callbacks and resume events.

## Important APIs/Data Structures
- `struct acpi_sbs` holds the device-wide charger, host-controller, lock, and up to four `struct acpi_battery` slots.
- `info_readers[]` and `state_readers[]` describe SMBus commands and destination offsets for battery info/state collection.
- `acpi_battery_get_info()`, `acpi_battery_get_state()`, `acpi_battery_read()`, and `acpi_ac_get_present()` perform SMBus transactions.
- Power-supply integration is through `acpi_sbs_battery_get_property()` and `sbs_get_ac_property()`.
- Driver lifecycle is centered on `acpi_sbs_probe()`, `acpi_sbs_remove()`, and `acpi_sbs_callback()`.

## Control Flow
- Probe allocates `struct acpi_sbs`, resolves the host-controller driver data from the parent platform device, optionally registers an AC adapter, then queries the SBS manager for supported battery slots unless the machine is an Apple platform.
- Each battery slot runs `acpi_battery_read()`, which may use the SBS manager to select a slot, refresh static info on insertion, then refresh dynamic state subject to the `cache_time` timeout.
- Properties are scaled from SBS units into power-supply units, with charge-versus-energy property sets chosen from the battery mode bit.
- The SMBus callback rechecks charger and battery presence and emits `power_supply_changed()` notifications only on presence transitions.
- Remove unregisters the callback, all battery supplies, and the charger under the device mutex.

## Dependencies
- Depends on the SBS host-controller interface in `sbshc.h`, ACPI battery helpers, the power-supply framework, and Apple-platform detection.
- Uses SMBus word/block transactions and simple jiffies-based caching.

## Integration Points
- This driver sits above the SBS host controller and below generic power-supply userspace/kernel consumers.
- It exposes one AC supply and up to four battery supplies depending on manager-reported support.

## Risks
- SMBus transaction failures are common failure points; the code often turns them into battery absence, which favors availability but can blur transport errors versus real removal.
- Manager-less fallback assumes only battery slot 0 is meaningful, which is correct for simple systems but not for all hardware models.
- Cache timing affects responsiveness of reported state and alarms.

## Test/Build Signals
- Module parameter `cache_time` is the main runtime tuning knob.
- Good validation includes manager-present versus manager-absent systems, hotplug/presence changes via the callback path, alarm sysfs writes, and resume-triggered refresh behavior.
