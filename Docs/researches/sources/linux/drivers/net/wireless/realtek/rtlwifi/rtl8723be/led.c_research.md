# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/led.c

## Purpose
`led.c` provides software LED control for RTL8723BE LED pins, mapping rtlwifi LED actions to MAC LED configuration register writes.

## Important APIs/data structures
- `rtl8723be_sw_led_on` drives supported LED pins on through `REG_LEDCFG1` or `REG_LEDCFG2`.
- `rtl8723be_sw_led_off` drives LEDs off and handles open-drain LED behavior by also updating `REG_MAC_PINMUX_CFG`.
- `_rtl8723be_sw_led_control` maps high-level `enum led_ctl_mode` actions to on/off behavior for `rtlpriv->ledctl.sw_led0`.
- `rtl8723be_led_control` filters LED actions while RF is off for reasons stronger than normal power save.

## Control flow
The public control function first rejects TX/RX/link/survey/power-on actions if RF is disabled for a non-PS reason. Otherwise it logs the action and delegates to `_rtl8723be_sw_led_control`. Power-on, link, and no-link actions turn the LED on; power-off turns it off; other actions are ignored.

## Dependencies
The file depends on rtlwifi base types from `wifi.h`, PCI/power state from `pci.h`, local register definitions from `reg.h`, and declarations from `led.h`. It uses MMIO byte accessors and RF-off reason values in `rtl_ps_ctl`.

## Integration points
`hw.c` calls LED helpers during initialization, media-status changes, RF power transitions, and card disable through `rtlpriv->cfg->ops->led_control` or direct software LED helpers. The selected LED pin and open-drain mode are configured in shared driver state, including OEM customization in hardware setup.

## Risks
GPIO0 is accepted but has no implementation, so boards wired to GPIO0 would not visibly change. LED behavior depends on `led_opendrain`; wrong OEM/board detection can invert or disable visible LED state. The no-link action maps to LED on, which is a device-specific policy and could be surprising if reused without checking hardware expectations.

## Test/build signals
Build success verifies enum/register availability. Runtime signals include LED state changes on power on/off and link/no-link transitions, no LED activity while RF is hard-disabled, and correct behavior on open-drain boards.
