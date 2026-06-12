# Research: sources/linux/drivers/acpi/ac.c

## Purpose
This file implements the ACPI AC adapter driver. It exposes AC-line presence through the power-supply class and translates ACPI notifications into power-supply updates and ACPI netlink/notifier events.

## Important APIs/Data Structures
`struct acpi_ac` stores the `power_supply`, `power_supply_desc`, owning `acpi_device`, last `state`, and a battery notifier block. Core functions are `acpi_ac_get_state()`, `get_ac_property()`, `acpi_ac_notify()`, `acpi_ac_probe()`, `acpi_ac_remove()`, and `acpi_ac_resume()`. The ACPI match table is `ac_device_ids[] = { "ACPI0003" }`.

## Control Flow
Module init rejects disabled ACPI or AC/battery quirks, applies DMI quirks, and registers a platform driver. Probe fetches the ACPI companion, allocates `struct acpi_ac`, reads initial `_PSR`, registers a `POWER_SUPPLY_TYPE_MAINS` device, subscribes to the global ACPI battery notifier, and installs an ACPI notify handler. Runtime notifications funnel through `acpi_ac_notify()`: for AC status, bus check, or device check, optional delay quirks are applied, `_PSR` is reread, ACPI events are broadcast, and the power-supply core is told the charger changed. Resume rechecks state and issues `power_supply_changed()` on transitions.

## Dependencies
The file depends on the power-supply subsystem, ACPI notify infrastructure, DMI quirk matching, and battery-class notifications from `acpi/battery.h`.

## Integration Points
User-visible state is exported via the power-supply property `POWER_SUPPLY_PROP_ONLINE`. Firmware integration is via `_PSR` and ACPI notify events. The driver also contributes to ACPI notifier chains and netlink event flow.

## Risks
The `ac_only` quirk overrides firmware state entirely, so bad DMI matching would misreport power. Notification ordering is firmware-sensitive; the ThinkPad quirk exists because `_Qxx` EC handling may lag AC notifications. Probe allocates heap state manually rather than devm-managing it, so error unwinding correctness matters.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_AC`, producing module `ac`. Runtime signals include successful `_PSR` reads, power-supply registration, ACPI notify installation, DMI quirk behavior, and state changes visible via the power-supply class on plug/unplug and resume.
