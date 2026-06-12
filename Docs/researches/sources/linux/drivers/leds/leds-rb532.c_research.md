# Research: sources/linux/drivers/leds/leds-rb532.c

## Purpose
This small platform driver exposes the Routerboard532 user LED through the Linux LED class.

## Important APIs/Data Structures
The driver uses a single static `struct led_classdev rb532_uled`. Hardware access is via Routerboard/RC32434 latch helpers `set_latch_u5()` and `get_latch_u5()` with the `LO_ULED` bit.

## Control Flow
`rb532_led_probe()` registers the static LED class device. `rb532_led_set()` drives the latch bit low for LED on and high for LED off. `rb532_led_get()` reads the latch and returns `LED_FULL` when the bit is set, otherwise `LED_OFF`. `rb532_led_remove()` unregisters the class device.

## Dependencies
The file depends on the platform bus, LED class, and MIPS Routerboard-specific headers under `asm/mach-rc32434`.

## Integration Points
The platform device name is `rb532-led`, and the default trigger is `nand-disk`, integrating the board LED with storage activity by default.

## Risks
The static global class device assumes one instance only. The set/get polarity is hardware-specific and easy to invert if latch semantics change. There is no managed registration, so remove must always run cleanly.

## Test/Build Signals
Build coverage is architecture-specific because of the RC32434 headers. Runtime validation is simple: probe the platform device, toggle brightness, confirm latch polarity, and check that the `nand-disk` trigger attaches as expected.
