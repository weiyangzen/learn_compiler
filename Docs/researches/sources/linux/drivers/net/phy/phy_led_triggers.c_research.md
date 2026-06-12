# Research: sources/linux/drivers/net/phy/phy_led_triggers.c

## Purpose
`phy_led_triggers.c` implements legacy LED trigger support for PHY link state and negotiated speed. It creates a link trigger plus one trigger per supported speed and updates those triggers when phylib reports link or speed changes.

## Important APIs/Data Structures
- `struct phy_device`: holds `phy_num_led_triggers`, `phy_led_triggers`, `led_link_trigger`, `last_triggered`, `speed`, `link`, and `attached_dev`.
- `struct phy_led_trigger`: stores a speed, formatted trigger name, and embedded LED trigger.
- Public APIs are `phy_led_triggers_register()`, `phy_led_triggers_unregister()`, and `phy_led_trigger_change_speed()`.
- Helper APIs include `phy_supported_speeds()` and `phy_speed_to_str()` from other phylib files, and `led_trigger_register()` / `led_trigger_event()` from the LED subsystem.

## Control Flow
Registration asks `phy_supported_speeds()` for the PHY's supported speed list. If no speeds are present, no triggers are registered. Otherwise it allocates and registers a `<bus>:<addr>:link` trigger, allocates an array of speed triggers, formats each name using `phy_speed_to_str()`, registers them, clears `last_triggered`, and calls `phy_led_trigger_change_speed()` to reflect the current state.

Speed changes check `phy->link`. If link is down, the previous speed trigger and link trigger are turned off. If link is up, the code finds the trigger matching `phy->speed`; missing triggers produce a netdev alert and clear LEDs. When the speed differs from the last triggered speed, the previous speed trigger is turned off, the link trigger is turned on if needed, and the new speed trigger is set to full brightness.

Unregistration unregisters every speed trigger, frees the trigger array, then unregisters and frees the link trigger.

## Dependencies
- Linux LED trigger subsystem.
- Linux PHY and netdevice APIs.
- Local `phylib-internal.h` for supported-speed enumeration.
- `phy-core.c` string conversion affects trigger names.

## Integration Points
- `phy_device.c` registers these triggers during `phy_probe()` for PHYs not on SFP modules and unregisters them during probe failure/remove.
- `phy.c` calls `phy_led_trigger_change_speed()` from `phy_link_up()` and `phy_link_down()`.
- Userspace can bind LEDs to the generated trigger names through the LED trigger interface.

## Risks
- Trigger allocation uses a fixed local array of 50 speeds; future capability expansion beyond that count would truncate trigger creation.
- Missing speed trigger for a reported speed turns off link indication and logs an alert, so supported-speed discovery must align with runtime speed reporting.
- `phy_led_triggers_unregister()` does not explicitly clear `last_triggered`; callers rely on the PHY teardown/probe lifecycle.
- This legacy trigger mechanism coexists with newer PHY LED class-device support in `phy_device.c`, so configurations must avoid confusing duplicate LED control paths.

## Test/Build Signals
- Build requires LED trigger support paths from the kernel LED subsystem.
- Runtime signals include LED trigger names based on `PHY_ID_FMT`, netdev alerts for unsupported speed triggers, and LED brightness transitions on link changes.
- Useful tests cover registration with no supported speeds, multi-speed PHYs, link down cleanup, speed changes, allocation failure rollback, and unregister after partial registration failure.
