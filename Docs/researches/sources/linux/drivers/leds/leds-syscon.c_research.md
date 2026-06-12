# Research: sources/linux/drivers/leds/leds-syscon.c

## Purpose
This built-in platform driver exposes a single syscon register bit as an LED.

## Important APIs/Data Structures
`struct syscon_led` stores the `led_classdev`, parent syscon regmap, register offset, bit mask, and cached boolean state. The driver uses `syscon_node_to_regmap()`, `regmap_update_bits()`, and `devm_led_classdev_register_ext()`.

## Control Flow
`syscon_led_probe()` obtains the parent syscon regmap, allocates state, reads `reg` or legacy `offset` plus `mask`, applies the firmware default state (`on`, `off`, or `keep`), sets the brightness callback, registers the LED, and stores driver data. `syscon_led_set()` writes either zero or the configured mask to the target register bits.

## Dependencies
The driver depends on OF, syscon MFD support, regmap, platform devices, and LED class. It matches compatible `register-bit-led` and is registered as a built-in platform driver.

## Integration Points
The LED node is expected to be a child of a syscon provider. Firmware supplies the register offset, mask, and default state; LED naming comes from LED core firmware parsing.

## Risks
Only a single bitmask per device is supported. Cached `state` is not exposed by a brightness_get callback, so it mostly tracks internal writes. Incorrect syscon parent or mask can modify unrelated hardware bits.

## Test/Build Signals
Build requires syscon and regmap support. Runtime tests should validate both `reg` and `offset` properties, default-state keep reads, default on/off writes, and suppression of manual bind attributes.
