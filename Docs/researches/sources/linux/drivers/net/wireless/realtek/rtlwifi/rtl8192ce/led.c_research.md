# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/led.c

## Purpose
This file implements software LED control for RTL8192CE. It translates rtlwifi LED actions into writes to the `REG_LEDCFG2` hardware register, with basic power-state filtering so radio-off states do not show activity LEDs.

## Important APIs/Data Structures
The public APIs are `rtl92ce_sw_led_on`, `rtl92ce_sw_led_off`, and `rtl92ce_led_control`. The code uses `enum rtl_led_pin`, `enum led_ctl_mode`, `rtlpriv->ledctl.sw_led0`, `rtlpriv->ledctl.led_opendrain`, and `rtl_ps_ctl->rfoff_reason`.

## Control Flow
`rtl92ce_sw_led_on` reads `REG_LEDCFG2` and sets pin-specific bits for `LED_PIN_LED0` or `LED_PIN_LED1`; GPIO0 is ignored. `rtl92ce_sw_led_off` similarly masks the register and writes off-state values, using a different LED0 bit pattern when open-drain mode is enabled. `_rtl92ce_sw_led_control` maps power-on, link, and no-link events to LED on, and power-off to LED off. `rtl92ce_led_control` suppresses activity/link-like actions when RF is off for a reason stronger than power save, then delegates to the software controller.

## Dependencies
The implementation depends on rtlwifi IO helpers, `REG_LEDCFG2` from `reg.h`, LED enums and fields from common rtlwifi headers, and power-save state from `struct rtl_ps_ctl`.

## Integration Points
`sw.c` registers `rtl92ce_led_control` in `rtl_hal_ops`. `hw.c` calls LED control during media status changes, RF power transitions, and card disable. EEPROM customization in `hw.c` can set `led_opendrain`, which changes LED off behavior.

## Risks
Only LED0 and LED1 are actively implemented; GPIO0 actions are ignored. The register bit patterns are board-specific, and wrong open-drain handling can invert or leave LEDs stuck. Filtering based on `rfoff_reason` may suppress visible state changes if power-state reasons are mismanaged elsewhere.

## Test/Build Signals
Build coverage comes from `led.o` in the rtl8192ce module. Runtime signals include LED changes on power-on, link/no-link, and power-off events, plus correct behavior on HP/open-drain variants detected by EEPROM customization.
