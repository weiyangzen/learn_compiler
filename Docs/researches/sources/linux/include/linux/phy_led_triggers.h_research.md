# Research: sources/linux/include/linux/phy_led_triggers.h

## Purpose
`phy_led_triggers.h` defines optional LED trigger support for Ethernet PHY link and speed indicators.

## Important APIs/Data Structures
- `PHY_LED_TRIGGER_SPEED_SUFFIX_SIZE` and `PHY_LINK_LED_TRIGGER_NAME_SIZE` define trigger name sizing.
- `struct phy_led_trigger` embeds `struct led_trigger`, a generated name, and an associated speed.
- `phy_led_triggers_register()`, `phy_led_triggers_unregister()`, and `phy_led_trigger_change_speed()` manage PHY LED triggers when `CONFIG_LED_TRIGGER_PHY` is enabled.
- Disabled stubs return success or no-op.

## Control Flow
When a PHY is registered, phylib can register LED triggers for link/speed states. On link speed changes, `phy_led_trigger_change_speed()` updates active trigger state. During removal, triggers are unregistered.

## Dependencies
With LED trigger support enabled, the header includes `linux/leds.h` and `linux/phy.h`. It relies on MDIO bus ID and address sizing from the PHY framework.

## Integration Points
It connects phylib link-state changes to the Linux LED trigger subsystem so board LEDs can follow PHY link and speed.

## Risks
Name sizing depends on MDIO identifiers and speed suffix length; changes must avoid truncation. Disabled stubs can make LED-trigger setup appear successful even though no trigger is available, which callers should treat as optional behavior.

## Test/Build Signals
Build signals include `CONFIG_LED_TRIGGER_PHY` enabled and disabled. Runtime signals include LED trigger registration in sysfs and trigger changes when PHY link speed changes.
