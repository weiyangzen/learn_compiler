# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00leds.c

## Purpose
`rt2x00leds.c` implements generic LED class integration for rt2x00 radio, association, activity, and signal-quality LEDs. It registers class devices, updates brightness, sets default blink timing, and handles suspend/resume/unregister cleanup.

## Important APIs/Data Structures
Public functions include `rt2x00leds_led_quality()`, `rt2x00led_led_activity()`, `rt2x00leds_led_assoc()`, `rt2x00leds_led_radio()`, `rt2x00leds_register()`, `rt2x00leds_unregister()`, `rt2x00leds_suspend()`, and `rt2x00leds_resume()`. It operates on `struct rt2x00_led` instances embedded in `struct rt2x00_dev`.

## Control Flow
Quality updates map RSSI plus device offset into six coarse brightness levels and avoid sending `LED_OFF` for quality LEDs. Radio, association, and activity LEDs use simple full/off brightness updates if registered. Registration builds LED names from driver name and phy name, registers initialized LEDs, and sets radio blink periods to 70 ms on and 30 ms off when supported. Unregister removes class devices and turns LEDs off unless already suspended. Suspend/resume uses LED class helpers and forces brightness off afterward.

## Dependencies
The file depends on the Linux LED class API, wiphy device/name helpers, and rt2x00 LED metadata. It is compiled behind `CONFIG_RT2X00_LIB_LEDS` through declarations in `rt2x00lib.h`.

## Integration Points
Generic device probe calls `rt2x00leds_register()`, remove calls unregister, suspend/resume call LED suspend/resume helpers, firmware load resets association LED, radio enable/disable toggles radio/activity LEDs, and link tuning updates quality LEDs.

## Risks
LED brightness callbacks are driver-provided and may touch hardware, so unregister/suspend ordering matters. Names are stack buffers passed to `led_classdev_register()` through `led_dev.name`; this relies on LED core copying or retaining safely according to kernel expectations. Quality mapping is coarse and depends on `rssi_offset`.

## Test/Build Signals
Build with LED support enabled. Runtime signals include `/sys/class/leds` entries with expected names, radio/activity toggling on start/stop, association LED reset after firmware load, quality brightness changing with RSSI, and LEDs turning off during remove/suspend/resume.
