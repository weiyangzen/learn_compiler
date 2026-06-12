# Research: sources/linux/drivers/leds/leds-cros_ec.c

## Purpose
`leds-cros_ec.c` exposes ChromeOS EC LEDs through the Linux LED multicolor class. It queries the EC for supported LED IDs and color brightness ranges, then sends LED_CONTROL commands for manual colors or automatic EC control.

## Important APIs/Data Structures
`struct cros_ec_led_priv` embeds `struct led_classdev_mc`, a `struct cros_ec_device *`, and an EC LED ID. Color/function lookup tables translate EC color IDs to Linux LED color IDs and EC LED IDs to LED functions. `union cros_ec_led_cmd_data` carries command request/response buffers.

## Control Flow
Probe registers a `chromeos-auto` hardware trigger, then loops through `EC_LED_ID_COUNT`. For each ID, it sends a query command, skips unknown LEDs, allocates private state and subleds, validates that all supported colors share one max brightness, builds a `chromeos:<color>:<function>` name, and registers a multicolor LED. Brightness writes compute sub-LED components with `led_mc_calc_color_components()` and send EC brightness values. Activating the hardware trigger sends `EC_LED_FLAGS_AUTO`.

## Dependencies
The driver depends on ChromeOS EC protocol helpers (`cros_ec_cmd()`), EC command definitions, LED multicolor APIs, platform-device parent data, and LED trigger registration.

## Integration Points
It binds to the `cros-ec-led` platform device ID. The parent device must provide `struct cros_ec_dev`. The local Makefile builds it from `CONFIG_LEDS_CROS_EC`.

## Risks
The multicolor API requires a uniform max brightness across colors; EC firmware reporting inconsistent ranges makes probe fail for that LED. Unsupported command handling differentiates unknown LEDs (`-EINVAL`) from unsupported feature (`-EOPNOTSUPP`). Names and color mappings must stay aligned with EC enum sizes, guarded by `static_assert`.

## Test/Build Signals
Build signal: `CONFIG_LEDS_CROS_EC` maps to `leds-cros_ec.o`. Runtime tests should cover EC query responses with zero colors, inconsistent brightness ranges, manual multicolor writes, and activation of the `chromeos-auto` trigger.
