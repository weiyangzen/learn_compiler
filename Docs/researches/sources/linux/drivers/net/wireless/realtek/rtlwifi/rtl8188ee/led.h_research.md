# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/led.h

## Purpose
`led.h` declares the RTL8188EE software LED control API implemented by `led.c`.

## Important APIs and Data Structures
- `rtl88ee_sw_led_on(struct ieee80211_hw *hw, enum rtl_led_pin pin)` turns a selected LED pin on.
- `rtl88ee_sw_led_off(struct ieee80211_hw *hw, enum rtl_led_pin pin)` turns a selected LED pin off.
- `rtl88ee_led_control(struct ieee80211_hw *hw, enum led_ctl_mode ledaction)` maps high-level LED actions to pin operations.
- The API depends on `enum rtl_led_pin` and `enum led_ctl_mode` from rtlwifi core headers.

## Control Flow
- The header has no executable control flow; it exposes LED functions for hardware lifecycle and RF/link-state code.

## Dependencies
- Requires `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode` to be visible from the including file.
- The implementation depends on rtl8188ee register definitions from `reg.h`.

## Integration Points
- Included by `led.c` and `hw.c`.
- Functions are used through direct calls and likely through the rtlwifi hardware ops `led_control` callback.

## Risks
- Header guard name references RTL92CE rather than RTL8188EE, creating a small maintenance hazard.
- No explicit include dependencies are present, so include order must supply the required types.

## Test/Build Signals
- Compile-time type/prototype checks are the main signal.
- Runtime behavior is validated through `led.c` LED action tests.
