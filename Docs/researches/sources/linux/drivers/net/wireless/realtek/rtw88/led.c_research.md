# Research: sources/linux/drivers/net/wireless/realtek/rtw88/led.c

## Purpose
`led.c` registers and unregisters the rtw88 LED class device when LED support is enabled. It bridges mac80211 throughput-triggered LED behavior to the chip-specific `led_set` operation.

## Important APIs/Data Structures
- `rtw_led_init()` initializes `rtwdev->led_cdev`, assigns the blocking brightness callback, creates a device-specific LED name, sets max brightness, creates the mac80211 throughput trigger, and registers the LED class device.
- `rtw_led_deinit()` turns the LED off through chip ops and unregisters the class device if registration succeeded.
- `rtw_led_set()` is the blocking brightness callback and calls `rtwdev->chip->ops->led_set()` under `rtwdev->mutex`.
- The local `ieee80211_tpt_blink` table maps throughput thresholds to blink times.

## Control Flow
Initialization exits early if the chip does not provide `led_set`. Otherwise it configures `led_classdev`, builds a name of the form `rtw88-<device>`, creates a throughput trigger with radio flag support, and registers with the LED subsystem. Brightness changes lock the device mutex before delegating to chip ops. Deinit is guarded by `rtwdev->led_registered`.

## Dependencies
This file depends on `led.h` for prototypes and `debug.h` for warning logs. It relies on driver core fields in `struct rtw_dev`, mac80211 LED trigger creation, and the kernel LED class API.

## Integration Points
Chip-specific LED behavior is supplied through `rtwdev->chip->ops->led_set`. The LED trigger is tied to `rtwdev->hw`, so mac80211 traffic/radio state drives blinking. `led.h` supplies no-op wrappers when `CONFIG_RTW88_LEDS` is disabled.

## Risks
If `led_set` sleeps unexpectedly or assumes a different lock context, the blocking brightness callback can interact poorly with LED subsystem calls. `rtw_led_deinit()` calls chip `led_set` without taking `rtwdev->mutex`, unlike `rtw_led_set()`, so chip implementations must tolerate that context or surrounding teardown must serialize hardware access.

## Test/Build Signals
Build signals are clean compilation with `CONFIG_RTW88_LEDS` enabled and disabled. Runtime signals include successful LED class registration, correct LED name, throughput-trigger blinking, warning logs absent during registration, and LED turning off during deinit.
