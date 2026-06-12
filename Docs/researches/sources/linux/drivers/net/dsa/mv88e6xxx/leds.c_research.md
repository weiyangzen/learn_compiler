# Research: sources/linux/drivers/net/dsa/mv88e6xxx/leds.c

## Purpose
`leds.c` registers per-port LED class devices for mv88e6xxx ports and maps Linux LED brightness, blinking, and netdev hardware trigger rules to Marvell port LED selector registers.

## Important APIs/data structures
The main public function is `mv88e6xxx_port_setup_leds()`. Internal state is represented by `struct mv88e6xxx_led_hwconfig`, the `mv88e6352_led_hwconfigs[]` selector lookup table, and per-port `led0`/`led1` classdevs stored in `struct mv88e6xxx_port`. Register access goes through `mv88e6xxx_port_led_read()` and `mv88e6xxx_port_led_write()`.

## Control flow
Brightness operations read the LED01 control selector, clear the target LED selector bits, write forced ON or OFF selector values, and update the hardware register under the mv88e6xxx register lock. Blink operations select a hardware-supported period/duty encoding, then force the LED to blink. Hardware control checks match requested netdev rules against the 6352 selector table, preferring non-blink selectors and falling back to blink-on-activity selectors. Setup parses each port fwnode `leds` child, validates `reg` as LED 0 or 1, applies default state, fills LED class callbacks, assigns the `netdev` hardware trigger, and registers the classdev.

## Dependencies
The file depends on Linux LED and firmware-node APIs, DSA port-to-netdev helpers, `chip.h`, `port.h`, Global2 inclusion for shared definitions, and port LED control masks from the port register header.

## Integration points
The port setup path calls `mv88e6xxx_port_setup_leds()` per port. Linux LED subsystem calls the registered brightness, blink, hardware-control, and get-device callbacks. The netdev trigger uses `hw_control_get_device()` to associate LEDs with the DSA user netdev.

## Risks
The hardware selector table is explicitly 6352-focused, so other families may reject valid rules or program wrong selectors until they get their own table. Only ports 0 through 5 are accepted. Hardware blinking supports only fixed period values and otherwise falls back with `-EINVAL`. Device-tree/fwnode parsing errors can abort setup for the current port. Forced blink/off/on selectors return zero hardware-control rules, which can hide the prior trigger mode.

## Test/build signals
Build signals require LED classdev hardware-control callbacks and trigger constants. Runtime signals include LED class devices appearing with stable names, device-tree default states applied, brightness and blink controls changing hardware, `netdev` trigger offload accepting supported rule combinations, and unsupported rules returning `-EOPNOTSUPP`.
