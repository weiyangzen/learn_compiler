# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/led.c

## Purpose
This file implements software LED control for RTL8192SE. It turns LED pins on or off by manipulating the `LEDCFG` register and filters LED actions when RF power state indicates the device is off for reasons stronger than power-save.

## Important APIs and Data Structures
- `rtl92se_sw_led_on()` handles `LED_PIN_LED0` and `LED_PIN_LED1` by masking portions of `LEDCFG`; `LED_PIN_GPIO0` is currently a no-op.
- `rtl92se_sw_led_off()` programs off-state bits for LED0/LED1 and respects `rtlpriv->ledctl.led_opendrain` for LED0.
- `_rtl92se_sw_led_control()` maps high-level LED actions to pin on/off behavior.
- `rtl92se_led_control()` is the exported action filter and dispatcher.

## Control Flow
High-level callers invoke `rtl92se_led_control()`. It rejects TX/RX/link/survey/power-on actions when RF is off for non-power-save reasons, logs the action, and dispatches to `_rtl92se_sw_led_control()`. Power-on, link, and no-link actions turn the selected LED on; power-off turns it off; other actions are ignored.

## Dependencies
The file depends on rtlwifi shared `wifi.h` and `pci.h`, local `reg.h` for `LEDCFG`, and `led.h` for exported prototypes.

## Integration Points
`hw.c` calls LED helpers during hardware init, card disable, RF halt, power-domain refresh, and RF power-state transitions. The complete driver exposes `rtl92se_led_control()` through its HAL ops.

## Risks
`rtl92se_sw_led_off()` returns early when `rtlpriv->max_fw_size` is nonzero, which can prevent off writes after firmware sizing is set. Unsupported pins are logged but not handled. The LED model is minimal: TX/RX/site-survey blink actions are ignored, so user-visible activity may not reflect traffic.

## Test and Build Signals
Build signals include successful linkage of LED prototypes used by `hw.c`. Runtime signals include expected LED on at power/link/no-link, off at power-off and RF halt, correct open-drain behavior for LED0, and no LED changes while hardware RF-off filtering applies.
