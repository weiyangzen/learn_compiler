# Research: sources/linux/drivers/power/supply/power_supply_core.c

## Purpose
This file implements the universal power_supply class core. It owns class registration, power_supply device lifecycle, property dispatch, supplier relationships, change notifications, battery-info parsing and lookup helpers, extension registration, notifier support, thermal integration, LED/hwmon/sysfs hooks, and managed registration wrappers.

## Important APIs/Data Structures
The class is `power_supply_class`, with device type `power_supply_dev_type` and notifier chain `power_supply_notifier`. Public exported APIs include `power_supply_register`, `devm_power_supply_register`, `power_supply_unregister`, `power_supply_changed`, `power_supply_get_property`, `power_supply_set_property`, direct property accessors, supplier lookup helpers, battery-info helpers, notifier registration, and `power_supply_get_drvdata`.

Important internal structures are the embedded `struct device` inside `struct power_supply`, supplier arrays (`supplied_from`, `supplied_to`), `extensions_sem` and extension list, change work/deferred register work, wakeup source state, cached battery info, and optional thermal zone pointer.

## Control Flow
Class initialization calls `power_supply_init_attrs()` and registers the class at `subsys_initcall`. Registration validates the descriptor, allocates a power_supply, initializes its device, copies configuration data, resolves supplier relationships from firmware nodes or legacy properties, optionally parses battery info for battery supplies, initializes locks/work, adds the device, initializes wakeup, thermal, LED, and hwmon support, marks the supply initialized, and queues a delayed initial change notification.

`power_supply_changed()` marks a supply changed, keeps the device awake, and schedules work. The worker updates sysfs groups when requested, notifies dependent supplies via `external_power_changed`, updates LED triggers, calls the blocking notifier chain, emits a uevent, and releases the wakeup source after pending changes drain.

Property dispatch first checks lifetime state, then optional registered extensions, then the base descriptor, then constant battery-info-backed properties. Set-property dispatch follows the same extension-first model and falls back to descriptor `set_property`. Direct accessors skip extensions to avoid extension self-deadlock.

Battery-info parsing follows a `monitored-battery` fwnode, tries static Samsung SDI data first, then parses `simple-battery` properties, OCV tables, resistance tables, temperatures, chemistry, design values, and charge limits. Helper APIs interpolate OCV-to-capacity, temperature-to-resistance, VBAT-to-internal-resistance, and BTI resistance ranges.

## Dependencies
The core depends on Linux device/class infrastructure, notifier chains, fwnode/property APIs, workqueues, PM wakeup, thermal framework when enabled, fixed-point interpolation, sysfs/LED/hwmon helpers from the private header, and static Samsung SDI battery data.

## Integration Points
Every driver in this directory registers through this core. Sysfs and uevents are provided through `power_supply_sysfs.c`, LED triggers through `power_supply_leds.c`, hwmon through `power_supply_hwmon.c`, and thermal zones through the thermal framework. Supplier graph APIs connect chargers, AC/USB sources, and batteries, while extension APIs let other devices add non-conflicting properties to a registered supply.

## Risks
Registration is sensitive to probe ordering: unresolved firmware-node suppliers return `-EPROBE_DEFER`. Property callbacks can run from uevent/sysfs contexts, so drivers must be initialized enough before `use_cnt` is incremented. Extension registration rejects duplicate property ownership but must update sysfs and hwmon atomically on failure paths. Battery-info parsing allocates multiple devm tables and must unwind correctly on malformed data. Change notification work relies on flags and wakeup-source sequencing to avoid lost updates or premature suspend.

## Test/Build Signals
Build across configurations with sysfs, thermal, hwmon, and LED triggers enabled/disabled. Runtime signals include successful `/sys/class/power_supply` device creation, initial deferred uevents after probe completion, correct supplier-driven `external_power_changed` callbacks, stable property reads while supplies unregister, battery-info properties appearing for monitored batteries, thermal zones for supplies with temperature, hwmon devices for numeric properties, and extension add/remove updating sysfs and hwmon visibility.
