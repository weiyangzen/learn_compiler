# Research: sources/linux/drivers/input/misc/iqs626a.c

## Purpose
`iqs626a.c` is an I2C input driver for the Azoteq IQS626A capacitive touch controller. It exposes configured ULP, trackpad, generic capacitive, and Hall channels as Linux input events, and it can report either keypad-style events or trackpad coordinates/gestures depending on firmware-node configuration.

## Important APIs/Data Structures
The private state is `struct iqs626_private`, holding the I2C client, regmap, cached `struct iqs626_sys_reg`, completion used to wait for ATI, input devices for keypad and trackpad, touchscreen properties, event type/code tables, and suspend mode. Register layout structures such as `iqs626_ver_info`, `iqs626_flags`, channel register structs, and `iqs626_sys_reg` model the chip's raw register map with explicit endian conversion where needed. `iqs626_channels[]` describes supported logical channels, active masks, and allowed events, while `iqs626_events[]` maps event names to masks, state offsets, threshold offsets, and direction semantics.

## Control Flow
Probe allocates state, initializes an I2C regmap, verifies the product number, parses device properties into the cached system-register image, initializes input devices, requests a threaded IRQ, waits for ATI completion, and then registers the keypad after initial switch states have been reported. Property parsing reads global Azoteq properties, iterates channel child nodes, validates thresholds, hysteresis, ATI targets, pins, gestures, and trackpad settings, then writes the configured register block and triggers ATI/reset acknowledgement. The IRQ path calls `iqs626_report()`, which reads status flags, restores registers after unexpected reset, ignores in-progress ATI, computes Hall polarity from output data, reports configured key/switch states, completes the ATI wait, and reports trackpad coordinates or gesture key events.

## Dependencies
The driver depends on the I2C core, regmap, input core, touchscreen helpers, firmware-node property APIs, threaded IRQs, completions, and PM sleep hooks. It requires an OF match for `azoteq,iqs626a` and an interrupt line from the I2C client. Firmware properties under the device and channel child nodes are central to feature enablement.

## Integration Points
It integrates with the Linux input subsystem through separate keypad and trackpad input devices, with devicetree/fwnode data for channel and event mapping, with regmap over I2C for register access, and with PM through suspend/resume callbacks that force manual power modes. Unexpected watchdog resets are handled by rewriting the cached system register image.

## Risks
The driver has a large property-to-register translation surface, so invalid or stale devicetree data can silently disable capabilities or cause probe failures. Endianness is mixed across device fields, requiring careful use of `be16_to_cpu`, `cpu_to_be16`, and raw regmap reads/writes. The keypad is registered only after ATI completion, so IRQ timing, missing interrupt wiring, or ATI failures can block probe. Reset recovery rewrites the cached configuration but depends on that cache remaining authoritative.

## Test/Build Signals
Useful build signals are successful compilation with I2C, regmap, input, touchscreen, OF property, and PM dependencies enabled. Runtime signals include product-number verification, completion of ATI within 2 seconds, successful input registration for configured devices, correct input events for each configured child node, reset-recovery logs only on actual device resets, and suspend/resume power-mode transitions without spurious interrupts.
