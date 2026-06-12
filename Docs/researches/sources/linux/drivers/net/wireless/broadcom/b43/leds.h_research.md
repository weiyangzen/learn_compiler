# Research: sources/linux/drivers/net/wireless/broadcom/b43/leds.h

## Purpose
This header defines the optional B43 LED subsystem data structures, behavior values, and public APIs, with no-op stubs when LED support is disabled.

## Important APIs and Data Structures
With `CONFIG_B43_LEDS`, `struct b43_led` stores the owning `b43_wl`, `led_classdev`, GPIO index, active-low flag, LED name, atomic requested state, and cached hardware state. `struct b43_leds` groups TX, RX, radio, and association LEDs plus a stop flag and work item. `enum b43_led_behaviour` names SPROM behavior values such as activity, transfer, radio, mode, association, on, off, and inactive.

Public functions are `b43_leds_register`, `b43_leds_unregister`, `b43_leds_init`, `b43_leds_exit`, and `b43_leds_stop`. Disabled builds define an empty `struct b43_leds` and inline stubs.

## Control Flow
The header establishes the lifecycle expected by implementation code: register LED devices, initialize hardware state when the device starts, process brightness work while running, stop work before teardown, turn LEDs off at exit, and unregister class devices.

## Dependencies
The enabled branch depends on Linux LED class, workqueue, and integer types. Both branches forward declare B43 device structures to avoid unnecessary header coupling.

## Integration Points
`struct b43_wl` embeds `struct b43_leds`, and B43 main/radio lifecycle code calls the declared APIs. The implementation bridges SPROM LED behavior to mac80211 LED triggers and hardware GPIO.

## Risks
Config stubs mean callers must not depend on side effects when `CONFIG_B43_LEDS` is off. LED names are capped by `B43_LED_MAX_NAME_LEN`. Behavior enum values must match SPROM encoding masked by `B43_LED_BEHAVIOUR` and `B43_LED_ACTIVELOW`.

## Test and Build Signals
LED-enabled builds should compile against the LED class subsystem and expose real functions. LED-disabled builds should compile callers against empty stubs with no LED class dependency. Runtime LED tests should verify registration, trigger behavior, stop, exit, and unregister lifecycles.
