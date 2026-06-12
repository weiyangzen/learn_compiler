# Research: sources/linux/include/linux/leds.h

## Purpose
`leds.h` is the primary kernel LED core interface. It defines LED class devices, registration and devm lifecycle APIs, brightness/blink/pattern helpers, trigger integration, GPIO LED platform data, and optional trigger stubs for configurations without trigger support.

## Important APIs/Data Structures
Core types include `enum led_brightness`, `enum led_default_state`, `struct led_lookup_data`, `struct led_init_data`, `struct led_hw_trigger_type`, and `struct led_classdev`. `struct led_classdev` carries naming, brightness limits, color, flags, work flags, brightness/blink/pattern callbacks, device/sysfs state, default trigger, blink timer, workqueue fields, trigger state under `CONFIG_LEDS_TRIGGERS`, optional hardware-changed brightness state, and `led_access` locking. Public APIs register/unregister/suspend/resume LED classdevs, get LEDs by lookup or firmware node, set brightness synchronously or asynchronously, configure blinking and one-shot blinking, update brightness, enable/disable sysfs, compose names, and resolve color names. Trigger types and APIs are defined when triggers are enabled. Platform helpers include `struct led_info`, `struct led_platform_data`, `struct gpio_led`, `struct gpio_led_platform_data`, CPU/disk/MTD/flash/backlight trigger hooks, `struct led_pattern`, and audio LED identifiers.

## Control Flow
Drivers fill a `struct led_classdev` and register it through `led_classdev_register_ext()` or a devm wrapper. Brightness changes enter through LED core helpers, which choose non-sleeping, blocking, or deferred work paths based on driver callbacks and context. Blink requests either use hardware `blink_set` or software timer/work flags. Trigger registration binds trigger events to LED classdevs; disabled-trigger builds compile many trigger APIs to stubs. GPIO LED helpers register platform devices for GPIO-backed LEDs.

## Dependencies
The header depends on the device model, firmware nodes, mutexes, rwsems, spinlocks, timers, workqueues, GPIO descriptors, kernfs, and LED device-tree bindings. Trigger sections are gated by `CONFIG_LEDS_TRIGGERS`, hardware brightness notification by `CONFIG_LEDS_BRIGHTNESS_HW_CHANGED`, and several convenience hooks by subsystem-specific trigger configs.

## Integration Points
All LED class drivers include this file, including flash and multicolor extensions. Subsystems such as storage, MTD, CPU activity, flash/torch, backlight, and network triggers integrate through the trigger APIs. Device tree or firmware naming flows through `led_init_data` and `led_compose_name()`.

## Risks
Callback sleepability is critical: `brightness_set` must not sleep, while `brightness_set_blocking` may. Flag bits split status and control state; misuse can expose sysfs during unregister or miss suspend/resume behavior. Trigger locking, workqueue cancellation, and blink timer lifetime are common race points. Naming conflicts can affect userspace ABI.

## Test/Build Signals
Build coverage should include LED core with triggers enabled and disabled, GPIO LEDs, hardware brightness notification, flash/multicolor extensions, and representative drivers. Runtime signals include class registration, sysfs brightness, blocking and nonblocking brightness changes, blink fallback, trigger attach/detach, suspend/resume, device-managed cleanup, and name composition from firmware.
