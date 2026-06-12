# Research: sources/linux/drivers/input/input-leds.c

## Purpose

`input-leds.c` bridges input-device LED capabilities to the Linux LED class. It creates LED class devices for supported `LED_*` bits and maps LED brightness changes back into `EV_LED` input events.

## Important APIs/Data Structures

- `input_led_info[]` maps input LED codes to LED class names and optional default triggers.
- `struct input_led` stores a `led_classdev`, input handle, and `LED_*` code.
- `struct input_leds` owns one input handle and a flexible array of `input_led` entries.
- `input_leds_handler` is an input handler matching devices with `EV_LED`.
- `input_leds_brightness_get()` reads the input device's LED state bitmap.
- `input_leds_brightness_set()` injects `EV_LED` events to update the underlying device.

## Control Flow

Module init registers `input_leds_handler`. When an input device with `EV_LED` appears, `input_leds_connect()` counts named LED bits, allocates one aggregate structure, registers an input handle, opens the input device, and registers one LED class device per supported named LED. LED class writes call `input_leds_brightness_set()`, which uses `input_inject_event()` to pass the requested on/off state through input core.

Disconnect unregisters all LED class devices, frees their allocated names, closes and unregisters the input handle, and frees the aggregate. The handler's `.event` callback is intentionally empty because LED state is read through `brightness_get()` rather than mirrored into separate state.

## Dependencies

The file depends on the input core, LED class subsystem, module infrastructure, optional VT keyboard LED triggers, and optional sound-control LED triggers.

## Integration Points

Input keyboard and audio devices exposing `EV_LED` gain LED class entries named like `<input-device>::numlock` or `<input-device>::mute`. LED triggers can bind keyboard lock state or audio mute state to the LED class device. The bridge lets standard LED userspace manipulate input LEDs without talking to evdev directly.

## Risks

Only LED codes with names in `input_led_info[]` are exported; unsupported codes are silently skipped. The driver opens the input device for LED management, so open/close and inhibit interactions matter. LED class callbacks inject events, so grabs or input-core filtering can affect whether hardware receives updates.

## Test/Build Signals

Build signals include successful compilation with LED class support and optional trigger configs. Runtime signals include LED class devices appearing for keyboards or audio controls, `brightness_get` reflecting `input_dev->led`, writes to brightness generating `EV_LED` updates, and clean removal of class devices on input disconnect.
