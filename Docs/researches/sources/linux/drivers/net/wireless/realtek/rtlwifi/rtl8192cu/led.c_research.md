# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/led.c

## Purpose
This file implements low-level LED register operations for RTL8192CU and a policy gate for LED control actions. It toggles LED pins through `REG_LEDCFG2` and suppresses link/activity LED changes when RF is off for higher-priority reasons.

## Important APIs/Data Structures
The exported APIs are `rtl92cu_sw_led_on`, `rtl92cu_sw_led_off`, and `rtl92cu_led_control`. Inputs use `enum rtl_led_pin` and `enum led_ctl_mode`. Runtime state comes from `rtlpriv->ledctl.led_opendrain` and `rtl_ps_ctl::rfoff_reason`.

## Control Flow
`rtl92cu_sw_led_on` reads `REG_LEDCFG2` and writes pin-specific bit patterns for LED0 or LED1. `rtl92cu_sw_led_off` writes off patterns, using an open-drain variant for LED0 when configured. `rtl92cu_led_control` currently logs accepted actions and returns early for link/activity/power-on actions when RF-off reason is beyond power-save.

## Dependencies
The file depends on rtlwifi common state, USB include context, CU register definitions, and `led.h` declarations. It uses direct byte register access through `rtl_read_byte` and `rtl_write_byte`.

## Integration Points
`sw.c` registers `rtl92cu_led_control` in HAL ops. `hw.c` calls LED control during media status changes, card disable, and RF power transitions. The pin on/off helpers are available to shared LED policy code if wired through callbacks.

## Risks
The policy function is minimal and does not itself call the pin on/off helpers for most actions, so visible LED behavior depends on higher-level rtlwifi LED machinery. Incorrect `REG_LEDCFG2` bit handling can invert LEDs or conflict with open-drain wiring.

## Test/Build Signals
Build coverage comes through `sw.c` callback registration. Runtime signals include LED transitions on link/no-link/power-off, correct LED0 behavior with open-drain boards, and no LED activity while RF is administratively off.
