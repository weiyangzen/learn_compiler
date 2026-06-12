# Research: sources/linux/drivers/leds/leds-wm8350.c

## Purpose
This platform driver exposes a WM8350-driven LED using an ISINK current regulator and DCDC supply regulator.

## Important APIs/Data Structures
The driver uses an `isink_cur[]` lookup table of supported current limits. `struct wm8350_led` is defined by WM8350 headers and contains the LED class device, regulator handles, enabled/value state, spinlock, and max current index. Main APIs are regulator enable/disable and `regulator_set_current_limit()`.

## Control Flow
Probe requires platform data, validates maximum current, obtains `led_isink` and `led_vcc` regulators, allocates LED state, sets LED metadata, determines the closest supported max current index, initializes state, and registers the LED. Brightness set stores the value, disables regulators for off, otherwise scales brightness to a current table index, applies the current limit, and enables ISINK then DCDC. Remove unregisters and disables; shutdown forces off.

## Dependencies
The file depends on WM8350 PMIC platform data, regulator consumer APIs, platform devices, LED class, and suspend/resume LED flags.

## Integration Points
Board platform data provides LED name, default trigger, and maximum microamp setting. Regulator names `led_isink` and `led_vcc` bind to the PMIC regulator framework.

## Risks
Current scaling uses `BUG_ON()` if the computed index exceeds the table, so malformed state can crash the kernel. If disabling ISINK fails after DCDC was disabled, the driver attempts to re-enable DCDC. Registration is not devm-managed, so remove must unregister explicitly. The `enabled` state is initialized only from ISINK, not both regulators.

## Test/Build Signals
Build with WM8350 and regulator support. Runtime checks should validate platform data failure paths, max current warnings, brightness-to-current scaling, regulator ordering on enable/disable, suspend/resume behavior, and shutdown off behavior.
