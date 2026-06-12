# Research: sources/linux/drivers/leds/led-test.c

## Purpose
This file is a KUnit test suite for core LED framework behavior. It validates LED class registration defaults, duplicate-name handling, and lookup-table based LED acquisition.

## Important APIs/Data Structures
`struct led_test_ddata` stores a test `led_classdev` and parent KUnit device. `LED_TEST_POST_REG_BRIGHTNESS` is returned by `led_test_brightness_get()` to verify registration refreshes cached brightness. Test cases use `devm_led_classdev_register()`, `led_add_lookup()`, `led_remove_lookup()`, and `devm_led_get()`.

## Control Flow
`led_test_init()` creates a fake device and allocates private data. `led_test_class_register()` registers a LED named `led-test`, checks default `max_brightness` and brightness refresh, then registers colliding names to verify suffixing and `LED_REJECT_NAME_CONFLICT`. `led_test_class_add_lookup_and_get()` registers a LED, adds a lookup mapping from consumer id to provider name, calls `devm_led_get()`, and verifies it resolves the same class device. Cleanup removes the fake device.

## Dependencies
It depends on KUnit, `kunit/device.h`, the LED class, device core, and the LED lookup APIs.

## Integration Points
The test directly exercises the public APIs implemented by `led-class.c` and indirectly depends on `led-core.c` initialization during class registration.

## Risks
The suite covers framework mechanics, not hardware drivers, trigger behavior, sysfs writes, or PM paths. Because it uses devres-managed registration, it may miss manual unregister mistakes in drivers.

## Test/Build Signals
The build signal is successful compilation as part of LED KUnit tests. Runtime signal is a passing `leds` KUnit suite, especially the expected brightness value, unique name suffixes, conflict rejection, and lookup acquisition behavior.
