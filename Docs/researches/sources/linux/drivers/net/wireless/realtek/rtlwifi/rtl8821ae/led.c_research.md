# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.c

## Purpose

`led.c` implements software LED control for RTL8821AE and RTL8812AE PCI devices. It translates high-level `enum led_ctl_mode` actions into writes to LED configuration and pinmux registers, with separate register handling for the RTL8821AE and RTL8812AE hardware layouts.

## Important APIs/Data Structures

- `rtl8821ae_sw_led_on()` and `rtl8821ae_sw_led_off()` control RTL8821AE LED pins through `REG_LEDCFG2`, `REG_LEDCFG1`, and, for open-drain off handling, `REG_MAC_PINMUX_CFG`.
- `rtl8812ae_sw_led_on()` and `rtl8812ae_sw_led_off()` control RTL8812AE LED pins, mapping `LED_PIN_LED0` to `REG_LEDCFG1` and `LED_PIN_LED1` to `REG_LEDCFG2`.
- `rtl8821ae_led_control()` is the exported policy entry point. It filters LED actions while RF is off for reasons stronger than power save, logs the action, and delegates to `_rtl8821ae_sw_led_control()`.
- `_rtl8821ae_sw_led_control()` maps `LED_CTL_POWER_ON`, `LED_CTL_LINK`, and `LED_CTL_NO_LINK` to LED-on behavior, and `LED_CTL_POWER_OFF` to LED-off behavior. Other actions are ignored.
- Important state comes from `struct rtl_priv`, `rtlpriv->ledctl.sw_led0`, `rtlpriv->ledctl.led_opendrain`, `struct rtl_hal.hw_type`, and `struct rtl_ps_ctl.rfoff_reason`.

## Control Flow

The high-level path starts at `rtl8821ae_led_control()`. It first checks `ppsc->rfoff_reason`; transmit, receive, site-survey, link, no-link, start-to-link, and power-on LED actions are ignored when RF was turned off for a reason greater than `RF_CHANGE_BY_PS`. If allowed, the function logs the action and calls `_rtl8821ae_sw_led_control()`.

`_rtl8821ae_sw_led_control()` reads the configured software LED pin from `rtlpriv->ledctl.sw_led0` and dispatches by action. Power-on, link, and no-link actions turn the LED on. Power-off turns it off. The actual function is selected by `rtlhal->hw_type`, so RTL8812AE uses `rtl8812ae_sw_led_*()` and RTL8821AE uses `rtl8821ae_sw_led_*()`.

The RTL8821AE LED-on path only actively handles `LED_PIN_LED0` and `LED_PIN_LED1`; `LED_PIN_GPIO0` is a no-op. LED0 clears bit 6 of `REG_LEDCFG2` and writes high-nibble state plus bit 5. LED1 writes `REG_LEDCFG1` masked with `0x10`.

The RTL8821AE LED-off path starts from `REG_LEDCFG2`. LED0 either uses the open-drain sequence, setting software control and forcing GPIO input through `REG_MAC_PINMUX_CFG`, or writes a non-open-drain off pattern with bits 3 and 5. LED1 writes an off/software-control pattern to `REG_LEDCFG1`.

The RTL8812AE paths first choose the LED register by pin. On turns on software control by setting bit 5 and clearing hardware blink/control bits. Off either follows an open-drain flow with pinmux input mode or writes `0x28` to the selected LED register.

## Dependencies

- Includes shared `../wifi.h` and `../pci.h` for rtlwifi core types and helpers.
- Includes local `reg.h` for LED and pinmux register constants and `led.h` for exported prototypes.
- Uses `rtl_priv()`, `rtl_hal()`, `rtl_psc()`, `rtl_read_byte()`, `rtl_write_byte()`, and `rtl_dbg()`.
- Depends on enums and constants defined elsewhere, including `enum rtl_led_pin`, `enum led_ctl_mode`, `HARDWARE_TYPE_RTL8812AE`, `REG_LEDCFG1`, `REG_LEDCFG2`, `REG_MAC_PINMUX_CFG`, and RF-off reason constants.

## Integration Points

- `rtl8821ae_led_control()` is intended for the device ops `led_control` callback used by hardware/media-state code.
- `hw.c` calls the chip-specific `rtl8821ae_sw_led_*()` and `rtl8812ae_sw_led_*()` routines directly when refreshing LED state during MAC initialization.
- EEPROM parsing in `hw.c` sets `rtlpriv->ledctl.led_opendrain`, which affects the off sequence.
- Media-state changes in `hw.c` call the configured LED control operation after updating MSR and beacon behavior.
- Power management suppresses most LED actions while RF is off for non-PS reasons.

## Risks

- LED behavior is highly register-bit specific. Incorrect masks can switch between hardware LED control, software LED control, blink modes, or pinmux state.
- The RTL8812AE open-drain off path assigns `ledreg &= 0xd0`, which changes the register address variable rather than the read LED configuration value. That looks suspicious from the local code and should be treated carefully before reuse or modification.
- `LED_PIN_GPIO0` is effectively ignored in all paths, so configurations selecting it will not visibly change LED state.
- `LED_CTL_NO_LINK` maps to LED on, which may be intentional for this hardware policy but is counterintuitive and should be verified against expected LED behavior.
- LED changes are skipped based on RF-off reason in `rtl8821ae_led_control()`, but direct calls to chip-specific LED functions bypass that policy.

## Test/Build Signals

- Build should verify prototypes in `led.h` match the definitions in `led.c`.
- Runtime testing should cover both RTL8821AE and RTL8812AE hardware types, LED0 and LED1 pins, open-drain and non-open-drain modes, and RF-off filtering.
- Link-state tests should verify the visible LED result for power-on, link, no-link, and power-off actions.
- Register tracing is useful because most behavior is observable only through hardware LED pins and writes to `REG_LEDCFG1`, `REG_LEDCFG2`, and `REG_MAC_PINMUX_CFG`.
