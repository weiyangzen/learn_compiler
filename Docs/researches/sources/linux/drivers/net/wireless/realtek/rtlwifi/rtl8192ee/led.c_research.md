# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/led.c

## Purpose
`led.c` implements the RTL8192EE software LED control path. It maps rtlwifi LED actions to register-level GPIO/LED pin changes, while suppressing activity/link LED transitions when RF is powered off for reasons stronger than normal power saving.

## Important APIs/Data Structures
- `rtl92ee_sw_led_on()` drives supported LED pins on.
- `rtl92ee_sw_led_off()` drives supported LED pins off.
- `rtl92ee_led_control()` is the public action dispatcher for `enum led_ctl_mode`.
- `_rtl92ee_sw_led_control()` maps high-level actions to the configured software LED pin in `rtlpriv->ledctl.sw_led0`.
- `rtl_priv` and `rtl_ps_ctl` provide LED configuration and RF-off reason state.

## Control Flow
Public LED actions enter `rtl92ee_led_control()`. If RF is off for a reason above `RF_CHANGE_BY_PS`, transient actions such as TX/RX/site-survey/link/power-on are ignored. Otherwise the action is logged and passed to `_rtl92ee_sw_led_control()`, which turns the configured pin on for power-on/link/no-link and off for power-off.

For `LED_PIN_LED0`, on/off operations read `REG_GPIO_PIN_CTRL`, update bit fields controlling GPIO output and ownership, then write the dword back. `LED_PIN_GPIO0` and `LED_PIN_LED1` are recognized but do not currently program hardware.

## Dependencies
- Includes shared rtlwifi `wifi.h` and `pci.h` plus local `reg.h` and `led.h`.
- Uses register accessors `rtl_read_dword()` and `rtl_write_dword()`.
- Depends on `REG_GPIO_PIN_CTRL`, `REG_LEDCFG2`, `BIT()`, `enum rtl_led_pin`, and `enum led_ctl_mode`.

## Integration Points
- Called by `hw.c` when media status changes, hardware initializes, power state changes, or the card powers off.
- Exposed through `rtl92ee_led_control()` to the rtlwifi operation table for higher-level LED events.
- Uses `rtlpriv->ledctl.sw_led0`, which is initialized by the broader rtlwifi LED configuration.

## Risks
- Only `LED_PIN_LED0` has real register programming; other pins are no-ops despite being accepted switch cases.
- The off path uses `ledcfg |= ~BIT(21)`, which sets nearly all bits before clearing bit 29; that is a high-risk bit manipulation if copied or changed without hardware context.
- LED updates are direct register read-modify-write operations with no explicit lock in this file.

## Test/Build Signals
- Build coverage verifies the LED API matches `led.h` and that register constants are available from `reg.h`.
- Runtime debug logs under `COMP_LED` and `COMP_ERR` identify unsupported pins and LED actions.
