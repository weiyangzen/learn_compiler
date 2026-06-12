# Research: sources/linux/drivers/net/wireless/realtek/rtw88/led.h

## Purpose
`led.h` declares the rtw88 LED lifecycle hooks and hides LED support behind `CONFIG_RTW88_LEDS`.

## Important APIs/Data Structures
- `rtw_led_init(struct rtw_dev *rtwdev)` registers LED support when enabled.
- `rtw_led_deinit(struct rtw_dev *rtwdev)` unregisters LED support when enabled.
- Disabled builds provide inline no-op implementations for both functions.

## Control Flow
The header uses a compile-time branch: enabled builds call into `led.c`, while disabled builds erase LED lifecycle work at call sites.

## Dependencies
The prototypes depend on `struct rtw_dev`. Enabled builds require the LED class and mac80211 trigger logic implemented in `led.c`.

## Integration Points
Driver setup/teardown code can call LED lifecycle hooks unconditionally. `led.c` supplies the real behavior and chip ops provide the final hardware LED operation.

## Risks
No-op disabled builds mean any caller expecting LED side effects must be guarded by configuration or tolerate absence of LED behavior. Enabled builds require `led.c` to be linked wherever these declarations are used.

## Test/Build Signals
Compile both LED-enabled and LED-disabled configurations. Runtime validation for enabled builds is successful LED registration and unregister without warnings.
