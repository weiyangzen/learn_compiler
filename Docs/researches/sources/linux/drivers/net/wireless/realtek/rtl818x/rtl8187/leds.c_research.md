# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.c

## Purpose
This file implements optional LED class support for RTL8187 devices when `CONFIG_RTL8187_LEDS` is enabled. It maps mac80211 radio/TX/RX LED triggers to device GPIO or LED pins, with actual hardware writes deferred to workqueues.

## Important APIs/Data Structures
Public functions are `rtl8187_leds_init()` and `rtl8187_leds_exit()`. Internal callbacks include `led_turn_on()`, `led_turn_off()`, `rtl8187_led_brightness_set()`, `rtl8187_register_led()`, and `rtl8187_unregister_led()`. The file uses `struct rtl8187_led` instances stored in `struct rtl8187_priv`.

## Control Flow
Initialization chooses a LED pin from the EEPROM customer ID, initializes delayed work for on/off operations, and registers radio, TX, and RX LED class devices with mac80211 default triggers. Brightness changes update a static radio-on state: radio brightness turns the LED on/off, and TX/RX activity blinks only while radio is on. Workqueue handlers lock `conf_mutex`, verify the device and LED are active, then manipulate `GPIO0`, `GP_ENABLE`, or `PGSELECT` depending on pin type. Exit unregisters all LEDs and cancels pending work.

## Dependencies
The file depends on mac80211, USB device structures, EEPROM customer IDs from `leds.h`, and RTL8187 register access through `rtl8187.h`.

## Integration Points
`dev.c` calls LED init after successful `ieee80211_register_hw()` and LED exit on disconnect. mac80211 provides default radio/TX/RX trigger names. The LED subsystem invokes `brightness_set`.

## Risks
The static `radio_on` variable is shared across devices, which can be wrong with multiple adapters. `rtl8187_leds_exit()` unregisters all three LEDs unconditionally; correctness depends on init state. Hardware writes are skipped when no vif exists, so LED state may not mirror device power outside normal interface lifetime.

## Test/Build Signals
Compile coverage requires `CONFIG_RTL8187_LEDS`. Runtime logs include the EEPROM customer ID and registration failures. Hardware validation should check radio LED state, TX/RX blink behavior, disconnect cleanup, and supported customer IDs.
