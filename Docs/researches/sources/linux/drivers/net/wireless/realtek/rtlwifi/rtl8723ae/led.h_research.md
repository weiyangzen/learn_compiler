# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.h

## Purpose
`led.h` declares the RTL8723AE LED-control functions implemented in `led.c`. It provides the local API used by hardware, PHY, TRX, and HAL wiring code to drive chip LEDs.

## Important APIs and Data Structures
- `rtl8723e_sw_led_on(struct ieee80211_hw *hw, enum rtl_led_pin pin)`.
- `rtl8723e_sw_led_off(struct ieee80211_hw *hw, enum rtl_led_pin pin)`.
- `rtl8723e_led_control(struct ieee80211_hw *hw, enum led_ctl_mode ledaction)`.

## Control Flow
This header has no executable control flow. It defines include guards and function prototypes only.

## Dependencies
- Requires `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode` to be visible from including translation units.
- Paired with register definitions in `reg.h` through the implementation.

## Integration Points
- Included by `led.c`, `hw.c`, `trx.c`, and `sw.c`.
- `sw.c` exposes `rtl8723e_led_control()` as the HAL LED callback.

## Risks
- The include guard name still says `RTL92CE`, which is harmless for a single compile but can be confusing during maintenance.
- No local includes means include order must provide needed types.

## Test and Build Signals
- Build catches prototype/signature drift between `led.c` and users.
- Runtime validation belongs to `led.c` behavior through HAL LED actions.
