# Research: sources/linux/drivers/leds/leds-powernv.c

## Purpose
This file implements LED support for IBM PowerNV systems through OPAL firmware. It discovers OPAL LED nodes, creates LED class devices for supported LED types, and gets/sets LED state through OPAL calls.

## Important APIs/Data Structures
`led_type_map[]` maps OPAL LED type constants to user-visible descriptions (`identify`, `fault`, `attention`). `struct powernv_led_common` stores unload-disable state, maximum LED type mask, and a global mutex. `struct powernv_led_data` stores one LED class device, location code, OPAL LED type, and common data pointer. `powernv_led_set()` performs asynchronous OPAL set calls; `powernv_led_get()` performs OPAL get calls.

## Control Flow
Probe finds `/ibm,opal/leds`, allocates common state, initializes the mutex and max type, and calls `powernv_led_classdev()`. That helper iterates child location nodes and their `led-types` string list, allocating one LED class device per supported type. Brightness_set checks unload-disable state, serializes through the common mutex, allocates an OPAL async token, calls `opal_leds_set_ind()`, waits for completion, and releases the token. Brightness_get calls `opal_leds_get_ind()` and decodes the bit for the LED type.

## Dependencies
The driver depends on PowerNV OPAL firmware APIs, OF node parsing, platform devices, LED class APIs, mutexes, and big-endian OPAL mask/value types.

## Integration Points
Device-tree compatible `"ibm,opal-v3-led"` binds this platform driver, while actual LED inventory is discovered at `/ibm,opal/leds`. LED names combine location code and LED type, for example `<loc>:identify`. Firmware and the service processor may modify LED state independently of Linux.

## Risks
The remove path sets `led_disabled` and destroys the mutex while devm-managed LED class devices may still exist until device teardown completes; late brightness calls after mutex destruction would be unsafe if they can occur. `powernv_led_classdev()` returns `-1` if no LEDs are created, which is not a conventional errno. OPAL async failures can leave LED state unknown, and firmware-independent service processor changes mean cached LED class brightness may not reflect hardware without brightness_get.

## Test/Build Signals
Build signals include PowerNV OPAL API availability. Runtime signals include discovery of `/ibm,opal/leds`, LED class devices for supported `led-types`, successful OPAL async set completions, brightness_get returning current firmware state, and no LED reset on module unload.
