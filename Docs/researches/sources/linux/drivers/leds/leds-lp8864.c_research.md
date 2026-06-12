# Research: sources/linux/drivers/leds/leds-lp8864.c

## Purpose
This file implements the TI LP8864/LP8866 display-cluster LED driver using a 16-bit little-endian regmap. It registers one LED class device, switches brightness control to the display brightness register, reports and clears supply/boost/LED faults, and handles optional power GPIO/regulator resources.

## Important APIs/Data Structures
`struct lp8864_led` stores the I2C client, LED class device, regmap, and an `led_status_mask` used to avoid repeatedly warning about persistent LED faults. `lp8864_fault_check()` decodes status bits into warning messages, clears writable status bits, and remembers non-clearable faults. `lp8864_brightness_set()` scales `LED_FULL` to a 16-bit register value. `lp8864_brightness_get()` reads and rescales the hardware value.

## Control Flow
Probe requires an available LED child node, enables optional `vled`, enables optional `enable` GPIO high with a managed disable action, initializes the 16-bit I2C regmap, sets `LP8864_USER_CONFIG1` so brightness is controlled by `LP8864_BRT_CONTROL`, clears existing faults, and registers the LED class device using the child fwnode. Brightness updates first run fault checking, then write the scaled brightness value.

## Dependencies
The driver depends on I2C, regmap with 16-bit little-endian values, LED class registration, GPIO descriptors, optional regulators, OF child nodes, and bitfield masks. It matches compatible `"ti,lp8864"`.

## Integration Points
The LED node provides naming through `devm_led_classdev_register_ext()`. Board integration may provide `vled` and `enable`. User space gets LED class brightness and brightness_get behavior, with fault information appearing in kernel logs.

## Risks
Only the first available child node is consumed, so multiple child nodes would be ignored. Fault-check logging can be triggered from brightness operations and may produce warnings during normal user interaction if hardware faults persist. The cached `led_status_mask` suppresses repeated reports of power-down-persistent faults, which is helpful for log noise but can obscure later troubleshooting without a power cycle.

## Test/Build Signals
Build signals include successful use of 16-bit regmap and LED class APIs. Runtime signals include successful setting of register brightness mode, no `Failed to read/clear faults` errors, LED class registration with default label `:display_cluster`, and brightness_get returning values consistent with brightness_set scaling.
