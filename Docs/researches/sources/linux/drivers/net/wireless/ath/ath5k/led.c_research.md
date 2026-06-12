# Research: sources/linux/drivers/net/wireless/ath/ath5k/led.c

## Purpose

`led.c` integrates ath5k vendor GPIO LEDs with the Linux LED subsystem and mac80211 LED triggers. It detects devices with known software-controlled LED pins, configures the GPIO, registers RX/TX LED class devices, and provides enable/off/unregister helpers.

## Important APIs/Data Structures

- `ath5k_led_devices[]` maps PCI device/subsystem IDs to LED GPIO pin and active polarity using `ATH_LED()`, `ATH_PIN()`, and `ATH_POLARITY()`.
- `ath5k_led_enable()` configures the selected GPIO as output and turns the LED off.
- `ath5k_led_off()` and internal `ath5k_led_on()` set the GPIO according to `ah->led_on`.
- `ath5k_led_brightness_set()` is the LED subsystem callback that maps brightness to GPIO on/off.
- `ath5k_register_led()` and `ath5k_unregister_led()` manage `struct led_classdev` registration state in `struct ath5k_led`.
- `ath5k_init_leds()` detects support, enables software LED state, and registers RX/TX LEDs. `ath5k_unregister_leds()` unregisters both.

## Control Flow

Initialization exits early unless `CONFIG_MAC80211_LEDS` is enabled and a PCI device is present. On non-AHB builds, `pci_match_id()` searches the known LED device table. A match sets `ATH_STAT_LEDSOFT`, stores GPIO pin and polarity in `ah`, configures the GPIO through `ath5k_led_enable()`, and registers RX and TX LED class devices with mac80211-provided trigger names.

Brightness changes arrive through `ath5k_led_brightness_set()`, recover the owning `struct ath5k_led` via `container_of()`, then call the GPIO on/off helpers. Unregister first removes class devices if registered, turns the GPIO LED off, and clears `led->ah`.

## Dependencies

- Includes `<linux/pci.h>` and `ath5k.h`.
- Depends on Linux LED class APIs (`led_classdev_register()`, `led_classdev_unregister()`, `enum led_brightness`) and mac80211 LED trigger helpers.
- Uses GPIO APIs from `gpio.c`: `ath5k_hw_set_gpio_output()` and `ath5k_hw_set_gpio()`.
- Uses PCI matching macros and subsystem vendor IDs for platform-specific LED quirks.

## Integration Points

- Base attach/start logic calls `ath5k_init_leds()` and `ath5k_led_enable()`.
- Stop/remove paths call `ath5k_unregister_leds()` and/or `ath5k_led_off()`.
- PCI suspend/resume calls `ath5k_led_off()` and `ath5k_led_enable()` to maintain LED state across power transitions.
- mac80211 LED triggers drive RX/TX activity through the registered class devices.

## Risks

- LED support is table-driven; unsupported laptops with GPIO LEDs will not light unless added to `ath5k_led_devices[]`.
- The file skips LED registration on AHB or missing `ah->pdev`, so GPIO LED support is effectively PCI quirk based.
- Wrong polarity or pin data can invert the LED or drive the wrong GPIO.
- If RX LED registration succeeds and TX registration fails, this code returns the error without explicit rollback in this file; caller cleanup must handle partial registration.

## Test/Build Signals

- Build behavior differs with `CONFIG_MAC80211_LEDS` and `CONFIG_ATH5K_AHB`.
- Runtime signals include successful LED class device creation named `ath5k-<wiphy>::rx` and `ath5k-<wiphy>::tx`.
- Hardware testing should verify LED off/on polarity, RX/TX trigger response, suspend/resume LED recovery, and unregister cleanup.
- PCI ID table changes should be tested on matching hardware because the code has no runtime validation that the selected GPIO is actually an LED.
