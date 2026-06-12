# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/led.h

## Purpose
This header exposes the RTL8192CE LED-control functions to the rest of the driver.

## Important APIs/Data Structures
It declares `rtl92ce_sw_led_on`, `rtl92ce_sw_led_off`, and `rtl92ce_led_control`. The APIs use common rtlwifi LED types: `enum rtl_led_pin` and `enum led_ctl_mode`.

## Control Flow
The header has no runtime flow. The declared functions are called when the hardware or core driver wants to show power, link, no-link, or power-off state through the device LEDs.

## Dependencies
The includer must already have `struct ieee80211_hw` and the LED enums in scope through rtlwifi headers. The implementation depends on `reg.h` for `REG_LEDCFG2`.

## Integration Points
`sw.c` registers `rtl92ce_led_control` in the HAL ops table. `hw.c` and common RF power logic trigger LED changes through that ops entry.

## Risks
Prototype changes must be coordinated with `led.c` and `sw.c`. Since the header exposes low-level on/off helpers, callers could bypass the RF-off filtering in `rtl92ce_led_control` if used carelessly.

## Test/Build Signals
Successful compilation of `led.c`, `hw.c`, and `sw.c` validates the declarations. Runtime signals are visible LED behavior during link and power transitions.
