# Research: sources/linux/drivers/leds/trigger/ledtrig-default-on.c

## Purpose
This trigger initializes a selected LED to the on state and otherwise provides no periodic behavior.

## Important APIs/Data Structures
The only behavior is `defon_trig_activate()`, which sets the LED brightness to `LED_FULL`. `defon_led_trigger` registers the trigger name `default-on`.

## Control Flow
When the trigger is activated, the LED class device brightness is set to full. The `module_led_trigger()` helper handles registration and unregistration.

## Dependencies
It depends on the LED trigger API and LED brightness helper APIs.

## Integration Points
Board firmware or device tree can use `linux,default-trigger = "default-on"` to power an indicator by default. Users can also select it through sysfs.

## Risks
There is no deactivate cleanup or state management beyond activation, so later brightness changes are controlled by the generic LED class behavior. Hardware with inverted semantics must be handled by the LED device driver, not this trigger.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_DEFAULT_ON`. Runtime signal is a visible `default-on` trigger and immediate full brightness after activation.
