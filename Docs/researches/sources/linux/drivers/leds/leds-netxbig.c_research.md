# Research: sources/linux/drivers/leds/leds-netxbig.c

## Purpose
This file implements LED support for LaCie 2Big/5Big Network series boards. It drives a GPIO-extension bus with address, data, and enable GPIOs to control per-LED mode and brightness registers, including SATA activity and hardware timer modes.

## Important APIs/Data Structures
`struct netxbig_gpio_ext` stores descriptor arrays for address/data lines and the enable line. `struct netxbig_led_platform_data` holds GPIO extension data, timer definitions, and LED templates parsed from DT. `struct netxbig_led_data` is the per-LED runtime state with LED class device, mode/brightness addresses, mode mapping, SATA state, timers, and a spinlock. The custom `sata` sysfs attribute toggles SATA activity mode.

## Control Flow
Probe builds platform data from DT, including resolving the `gpio-ext` phandle, acquiring GPIO descriptors from that device, parsing optional `timers`, and parsing LED child nodes. Each LED class device is then registered with brightness and blink callbacks. Brightness selects off, on, SATA, or existing timer mode and writes mode/brightness values through the GPIO extension. Blink maps requested delay pairs to DT-defined timer modes. The `sata` attribute switches between on and SATA modes while preserving off/timer states.

## Dependencies
The driver depends on OF platform device lookup, GPIO consumer APIs, spinlocks, LED class APIs, platform bus support, and DT properties such as `gpio-ext`, `timers`, `mode-addr`, `bright-addr`, `max-brightness`, and `mode-val`.

## Integration Points
The LED device references a separate GPIO-extension device with no bound driver, so this driver manually acquires and releases descriptors from that device. User space sees LED class brightness/blink plus optional `sata` attributes for LEDs whose mode table supports SATA. DT supplies all board-specific register and mode encodings.

## Risks
The GPIO extension bus has no readback, so initial LED class state may not match hardware and the driver intentionally avoids reinitializing bootloader LED state. The brightness register can be shared among SATA LEDs, so changing one LED brightness may affect others. The code must manually manage GPIO descriptors from a different device, making cleanup paths important. Unsupported timer delay pairs return `-EINVAL`.

## Test/Build Signals
Build signals include OF, GPIO, and LED class support. Runtime signals include successful `gpio-ext` phandle resolution, GPIO descriptor acquisition, LED class registration for all DT children, accepted blink rates matching `timers`, and visible SATA mode switching through the `sata` attribute.
