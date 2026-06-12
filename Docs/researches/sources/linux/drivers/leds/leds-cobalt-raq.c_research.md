# Research: sources/linux/drivers/leds/leds-cobalt-raq.c

## Purpose
This built-in platform driver controls Cobalt RaQ web and power-off LEDs through a memory-mapped LED port. It exposes two independent LED class devices.

## Important APIs/Data Structures
Global state includes `led_port`, cached `led_value`, and `led_value_lock`. Bit masks `LED_WEB` and `LED_POWER_OFF` select the two outputs. Static classdevs `raq::web` and `raq::power-off` use separate brightness callbacks.

## Control Flow
Probe maps the memory resource, registers the power-off LED, then registers the web LED. Each brightness callback takes the spinlock, sets or clears its bit in `led_value`, writes the combined byte to the port, and releases the lock. If web LED registration fails, probe unregisters the already-registered power-off LED. The driver is registered with `builtin_platform_driver()`.

## Dependencies
It depends on platform resources, MMIO access, spinlocks, LED class, and Cobalt platform setup. It includes export/init headers because it is built into the platform path rather than loaded through `module_platform_driver()`.

## Integration Points
The platform driver name is `cobalt-raq-leds`. User space sees two LED class devices that share one physical output register.

## Risks
Shared register updates require the spinlock to avoid lost bits between the two LEDs. There is no remove callback shown, so lifecycle assumes built-in platform lifetime. Global state prevents multiple instances.

## Test/Build Signals
Build with Cobalt platform, MMIO, and LED class. Runtime checks include both class devices registering, independent bit updates preserving the other LED state, correct failure unwind if second registration fails, and expected initial register value.
