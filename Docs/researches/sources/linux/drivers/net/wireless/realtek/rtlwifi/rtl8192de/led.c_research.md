# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/led.c

## Purpose
This file implements PCI RTL8192DE software LED control through LED configuration registers.

## Important APIs/Data Structures
Public functions are `rtl92de_sw_led_on`, `rtl92de_sw_led_off`, and `rtl92de_led_control`. Static `_rtl92ce_sw_led_control` maps high-level LED actions to on/off operations. It uses `enum rtl_led_pin`, `enum led_ctl_mode`, `rtlpriv->ledctl.sw_led0`, `rtlpriv->ledctl.led_opendrain`, EFUSE device IDs, and power-save RF-off reasons.

## Control Flow
LED-on flow switches by LED pin and writes `REG_LEDCFG2` or related registers with device-ID-specific bits for LED0. LED-off flow writes open-drain or normal off patterns. High-level control ignores activity/link/power-on LED actions when RF is off for reasons stronger than power save, logs the action, then maps power/link/no-link actions to on and power-off to off.

## Dependencies
It depends on rtlwifi, PCI, RTL8192D `reg.h`, and `led.h`. It uses `rtl_read_byte`, `rtl_write_byte`, and rtlwifi debug/error helpers.

## Integration Points
`rtl92de_hw_init` refreshes LED state after MAC reset. `rtl92de_card_disable` drives power-off LED state. `rtl92de_set_network_type` uses LED control for link/no-link state transitions.

## Risks
LED register bit patterns are board-specific; the device-ID exceptions for `0x8176` and `0x8193` must be preserved. `LED_PIN_LED1` on/off paths read/write `REG_LEDCFG1`/`REG_LEDCFG2` in a way that should be reviewed for hardware intent. LED actions are suppressed during some RF-off states, so UI state can appear stale if RF-off reason bookkeeping is wrong.

## Test/Build Signals
Build validates LED enum and register symbols. Runtime validation is visible LED behavior during power on/off, link/no-link changes, RF kill, and card disable.
