# Research: sources/linux/drivers/power/supply/power_supply_leds.c

## Purpose
This file implements LED trigger support for power_supply devices. It creates named LED triggers for batteries and generic power sources and updates those triggers when power_supply state changes.

## Important APIs/Data Structures
`struct power_supply_led_trigger` embeds `struct led_trigger` and stores the owning power_supply. `power_supply_register_led_trigger()` allocates and registers one trigger with a name derived from the power_supply descriptor name. `power_supply_update_leds()`, `power_supply_create_triggers()`, and `power_supply_remove_triggers()` are the core-facing entry points.

Battery supplies get triggers for charging-or-full, charging, full, charging-blink-full-solid, and charging-orange-full-green. Non-battery supplies get a single online trigger.

## Control Flow
During power_supply registration, the core calls `power_supply_create_triggers()`. Battery supplies allocate the battery trigger set; generic supplies allocate an online trigger. If trigger registration fails partway through battery setup, already-created triggers are removed.

When an LED binds to a trigger, activation calls `power_supply_update_leds()` to sync current state. Battery updates read `POWER_SUPPLY_PROP_STATUS` and drive trigger intensity: full turns on full-related triggers and green multi-color state, charging turns on charging triggers or blink/orange state, and all other states turn triggers off. Generic updates read `POWER_SUPPLY_PROP_ONLINE` and turn the online trigger on or off.

Unregister removes the created triggers and frees trigger names and wrappers.

## Dependencies
The file depends on the LED trigger subsystem, optional multi-color LED trigger event support through `led_mc_trigger_event`, the power_supply property API, and allocation helpers. It is compiled only when LED triggers are enabled through the private header path.

## Integration Points
`power_supply_core.c` creates triggers after thermal setup, updates them from the change-work path, and removes them during unregister. Users bind LED class devices to trigger names such as `<supply>-charging` or `<supply>-online`.

## Risks
Battery trigger behavior assumes `POWER_SUPPLY_PROP_STATUS` exists and is meaningful; if a battery descriptor lacks it, updates silently do nothing. Generic trigger behavior assumes `ONLINE` exists. Multi-color intensity arrays are fixed RGB triples and require compatible LED trigger consumers. Trigger names derive from power_supply names, so name changes affect userspace LED configuration.

## Test/Build Signals
Build with `CONFIG_LEDS_TRIGGERS`. Runtime signals include trigger names appearing for battery and non-battery supplies, LEDs syncing immediately when a trigger is activated, battery LEDs changing on charging/full/discharging transitions, online LEDs tracking AC/USB source state, and all triggers disappearing cleanly when the power_supply unregisters.
