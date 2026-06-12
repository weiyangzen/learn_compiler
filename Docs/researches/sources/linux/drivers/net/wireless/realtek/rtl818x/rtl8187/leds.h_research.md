# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.h

## Purpose
This header defines optional RTL8187 LED support types, EEPROM customer IDs, LED pin identifiers, and lifecycle prototypes.

## Important APIs/Data Structures
`RTL8187_LED_MAX_NAME_LEN` bounds LED class device names. Pin enum values are `LED_PIN_LED0`, `LED_PIN_LED1`, `LED_PIN_GPIO0`, and `LED_PIN_HW`. Customer ID enum values map EEPROM customer codes to vendor-specific LED wiring. `struct rtl8187_led` stores the owning `ieee80211_hw`, LED class device, selected pin, name buffer, and radio/TX/RX role flag. Public functions are `rtl8187_leds_init()` and `rtl8187_leds_exit()`.

## Control Flow
The header contributes no runtime flow. When `CONFIG_RTL8187_LEDS` is enabled, `dev.c` can embed `struct rtl8187_led` fields and call the lifecycle functions implemented in `leds.c`.

## Dependencies
The header depends on the LED subsystem and Linux types when enabled. It assumes `struct ieee80211_hw` is visible through includers.

## Integration Points
`rtl8187.h` includes this header so `struct rtl8187_priv` can contain LED state conditionally. `leds.c` consumes the pin and customer enums to select GPIO or LED register behavior.

## Risks
All declarations are compiled out when `CONFIG_RTL8187_LEDS` is disabled, so users must guard calls consistently. Name buffer sizing must remain compatible with generated names in `leds.c`.

## Test/Build Signals
Build with and without `CONFIG_RTL8187_LEDS` verifies conditional compilation. Runtime validation is through LED class device registration and trigger behavior.
