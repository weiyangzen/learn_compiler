# Research: sources/linux/include/linux/gpio_keys.h

## Purpose
This header defines platform data structures for the `gpio-keys` and polling GPIO keys input drivers.

## Important APIs/Data Structures
`struct gpio_keys_button` describes one key or switch: input code, GPIO number or IRQ, active-low polarity, label, event type, wakeup settings, debounce interval, sysfs disable permission, absolute-axis value, and optional dedicated wake IRQ. `struct gpio_keys_platform_data` groups button definitions, polling interval, autorepeat, enable/disable hooks, and input device name.

## Control Flow
Board/platform code provides a `gpio_keys_platform_data` instance to the driver. During probe the driver creates input events for each button, obtains GPIO or IRQ resources, applies debounce/wakeup settings, and calls optional platform enable/disable hooks around device state transitions.

## Dependencies
The header depends on basic Linux types and `struct device`; event codes and semantics are provided by input subsystem headers in users.

## Integration Points
It is consumed by input GPIO key drivers and legacy board files. The data maps platform GPIO/IRQ resources into input subsystem events such as `EV_KEY`, `EV_SW`, and `EV_ABS`.

## Risks
The integer GPIO field is legacy and `-1` means no GPIO. Active-low and wake IRQ settings must match hardware wiring. `can_disable` exposes userspace control, which can suppress input events if misused.

## Test/Build Signals
Build signals include gpio-keys driver users compiling platform data. Runtime signals include correct key press/release polarity, debounce timing, wake-from-suspend behavior, polling interval behavior, and sysfs disable handling.
