# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.c

## Purpose
`led.c` implements software LED control for RTL8723AE. It maps generic rtlwifi LED actions to chip-specific LED configuration register writes, including handling for open-drain LED wiring.

## Important APIs and Data Structures
- `rtl8723e_sw_led_on()` turns on a requested `enum rtl_led_pin`.
- `rtl8723e_sw_led_off()` turns off a requested LED pin and handles open-drain behavior through `rtlpriv->ledctl.led_opendrain`.
- `rtl8723e_led_control()` is the HAL-level LED action dispatcher used by `sw.c`.
- `_rtl8723e_sw_led_control()` maps `enum led_ctl_mode` values onto LED on/off operations.
- State comes from `rtlpriv->ledctl.sw_led0`, `rtlpriv->ledctl.led_opendrain`, and `rtl_ps_ctl::rfoff_reason`.

## Control Flow
`rtl8723e_led_control()` first suppresses activity/link/power-on LED actions when the RF-off reason is stronger than power-save. Otherwise it logs the action and delegates to `_rtl8723e_sw_led_control()`. The helper turns LED0 on for power-on, link, and no-link states, and turns it off for power-off.

The on/off functions switch on the selected LED pin. LED0 uses `REG_LEDCFG2`; LED1 uses `REG_LEDCFG1`; GPIO0 is intentionally a no-op. Open-drain LED0 shutdown also clears bit 0 of `REG_MAC_PINMUX_CFG`.

## Dependencies
- Includes rtlwifi core state from `../wifi.h` and PCI context from `../pci.h`.
- Uses LED and MAC pin register constants from `reg.h`.
- Declared by `led.h` and wired into `sw.c` as `.led_control`.

## Integration Points
- `hw.c` calls `rtl8723e_sw_led_on/off()` during MAC init refresh and uses `led_control` callbacks on media and power changes.
- `phy.c` RF power-state changes call the HAL `led_control` op to show link/no-link/power-off states.
- `sw.c` publishes `rtl8723e_led_control()` through `struct rtl_hal_ops`.

## Risks
- LED polarity and open-drain behavior are board/OEM dependent; wrong `led_opendrain` customization can invert or disable LEDs.
- GPIO0 is unimplemented, so callers expecting GPIO LED behavior will see no register change.
- Power-save gating suppresses several LED actions; changing RF-off reason semantics can make LEDs stale.

## Test and Build Signals
- Compile with `led.h`, `reg.h`, and rtlwifi LED enums available.
- Runtime checks are visible LED state changes on power-on, link, no-link, power-off, RF-kill, and driver unload.
