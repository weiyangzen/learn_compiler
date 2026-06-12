# Research: sources/linux/drivers/leds/leds-cpcap.c

## Purpose
`leds-cpcap.c` is a platform LED driver for Motorola CPCAP PMIC LED outputs. It supports red, green, blue, auxiliary display, and camera privacy LED variants selected by Device Tree compatible strings.

## Important APIs/Data Structures
`struct cpcap_led_info` describes the CPCAP register, writable mask, maximum brightness, and optional initialization mask/value for each LED type. `struct cpcap_led` embeds `struct led_classdev` plus a parent `regmap`, `vdd` regulator, mutex, and power state. Brightness is exposed through `brightness_set_blocking = cpcap_led_set`.

## Control Flow
Probe allocates one LED object, obtains match data, gets the parent regmap and `vdd` regulator, reads the `label` property into the LED name, applies chip-specific initialization bits, then registers the LED class device. Brightness changes take the mutex, enable the regulator for nonzero brightness, write CPCAP current/duty fields through `regmap_update_bits()`, and disable the regulator after turning the LED off. Off transitions first write `CPCAP_LED_NO_CURRENT` to avoid a documented hardware issue.

## Dependencies
The driver depends on the CPCAP MFD register definitions, a parent regmap, the regulator framework, platform-device probing, Device Tree match data, and the LED class framework.

## Integration Points
It binds to `motorola,cpcap-led-*` child devices under the CPCAP MFD. Linux LED users interact through the class device named by the `label` firmware property. The object is built from `CONFIG_LEDS_CPCAP` according to the local LED Makefile.

## Risks
The driver assumes `device_get_match_data()` returns a valid `cpcap_led_info`; missing match data would be unsafe before the register check. Power sequencing errors can leave the cached `powered` state wrong if regulator calls fail. Device Tree must supply a label and the parent must expose a regmap, so bad firmware data causes probe failure.

## Test/Build Signals
Build signal: `sources/linux/drivers/leds/Makefile` maps `CONFIG_LEDS_CPCAP` to `leds-cpcap.o`. Runtime validation should exercise each compatible string, regulator enable/disable paths, and off-to-on/off register writes on CPCAP hardware or a regmap test harness.
