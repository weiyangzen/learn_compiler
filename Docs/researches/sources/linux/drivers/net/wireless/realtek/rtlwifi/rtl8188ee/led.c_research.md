# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/led.c

## Purpose
`led.c` implements software LED control for RTL8188EE. It translates high-level LED actions into writes to LED configuration and pinmux registers, while respecting RF-off reasons that should suppress normal link/activity LED changes.

## Important APIs and Data Structures
- Exported functions: `rtl88ee_sw_led_on()`, `rtl88ee_sw_led_off()`, and `rtl88ee_led_control()`.
- Uses `enum rtl_led_pin` for pin selection and `enum led_ctl_mode` for action selection.
- Reads `rtlpriv->ledctl.sw_led0` and `rtlpriv->ledctl.led_opendrain` to choose target pin and open-drain behavior.
- Uses `struct rtl_ps_ctl` to suppress LED updates when RF is off for stronger reasons than normal power save.

## Control Flow
- `rtl88ee_sw_led_on()` switches by LED pin and writes `REG_LEDCFG2` for LED0 or `REG_LEDCFG1` for LED1; GPIO0 is a no-op.
- `rtl88ee_sw_led_off()` similarly switches by pin, and LED0 open-drain mode also clears bit 0 in `REG_MAC_PINMUX_CFG`.
- `_rtl88ee_sw_led_control()` maps `POWER_ON`, `LINK`, and `NO_LINK` to LED on, and `POWER_OFF` to LED off.
- `rtl88ee_led_control()` filters TX/RX/site-survey/link/power-on actions while RF is off for non-PS reasons, then delegates to software LED control.

## Dependencies
- Includes rtlwifi `wifi.h`, `pci.h`, and rtl8188ee `reg.h`, `led.h`.
- Depends on register accessors `rtl_read_byte()` and `rtl_write_byte()` and debug logging categories `COMP_LED`/`COMP_ERR`.

## Integration Points
- `hw.c` calls LED control during media-status changes, card disable, RF power-state transitions, and refresh after MAC init.
- PHY RF power-state code calls through `rtlpriv->cfg->ops->led_control()`, which points to this implementation in the driver ops.

## Risks
- Several LED actions such as TX/RX/site survey/start-to-link are ignored rather than blinked; this is a simple on/off policy.
- GPIO0 is unimplemented, so boards wired to GPIO0 would not get visible LED changes from this code.
- Open-drain handling touches pinmux state and can affect board-specific wiring if EFUSE/OEM behavior is wrong.

## Test/Build Signals
- Build signal is basic prototype/register symbol consistency.
- Runtime validation should check LED0/LED1 behavior for power-on, link/no-link, power-off, RF kill, and open-drain OEM settings.
