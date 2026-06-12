# Research: sources/linux/drivers/leds/leds.h

## Purpose
This internal LED core header declares shared helpers and global state used by LED core implementation files.

## Important APIs/Data Structures
It defines inline `led_get_brightness()` returning `led_cdev->brightness`, declares core helpers such as `led_init_core()`, `led_stop_software_blink()`, `led_set_brightness_nopm()`, and `led_set_brightness_nosleep()`, and exposes trigger binary attribute read/write helpers. It also declares global LED list synchronization objects `leds_list_lock` and `leds_list`.

## Control Flow
The header itself has no runtime control flow. Including C files use these declarations to initialize LED class devices, stop software blink, set brightness through no-PM/no-sleep paths, and access the global LED list under the read/write semaphore.

## Dependencies
It depends on `linux/rwsem.h` and public `linux/leds.h`. It is protected by `__LEDS_H_INCLUDED`.

## Integration Points
This header is internal to `drivers/leds`; it connects LED class implementation, trigger handling, and any in-tree helper code that needs LED core internals not exposed through public headers.

## Risks
Because it exposes global LED list objects, users must obey locking rules. `led_get_brightness()` is a direct field read and does not synchronize with concurrent updates. Expanding this header can unintentionally widen internal API coupling.

## Test/Build Signals
Build signals are compile/link success for LED core files that include the header. Behavioral validation comes indirectly from LED class and trigger tests covering brightness updates, software blink stopping, and trigger sysfs read/write.
