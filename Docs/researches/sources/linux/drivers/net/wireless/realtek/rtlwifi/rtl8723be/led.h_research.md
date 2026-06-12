# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/led.h

## Purpose
This header declares the RTL8723BE software LED control entry points used by hardware lifecycle and rtlwifi LED operation code.

## Important APIs/data structures
- `rtl8723be_sw_led_on` and `rtl8723be_sw_led_off` expose pin-level software LED control.
- `rtl8723be_led_control` exposes action-level LED control using `enum led_ctl_mode`.

## Control flow
The header has no runtime control flow. It defines the public interface implemented by `led.c`.

## Dependencies
It requires `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode` to be declared by including rtlwifi/mac80211 headers.

## Integration points
`hw.c` and the driver ops table call these declarations to reflect power and link state. The functions operate on LED state stored in `rtlpriv->ledctl`.

## Risks
The header is intentionally small, so the main risk is signature drift with `led.c` or operation table expectations. Since pin/action enum types are external, include ordering must provide their declarations.

## Test/build signals
Successful compilation of `hw.c`, `led.c`, and the rtl8723be ops table validates the declarations. Runtime validation is visible LED behavior during power and link transitions.
