# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.c

## Purpose

`led.c` integrates brcmsmac radio state indication with the Linux LED subsystem. It finds the SPROM-configured GPIO assigned to the "radio enabled" LED, requests that GPIO from the BCMA chipcommon GPIO controller, registers a `led_classdev`, and maps LED brightness changes to GPIO output state.

## Important APIs and Data Structures

- `BRCMS_LED_NO`, `BRCMS_LED_BEH_MASK`, `BRCMS_LED_AL_MASK`, and `BRCMS_LED_RADIO` encode the four SPROM GPIO LED slots and how to identify the radio LED and active-low polarity.
- `brcms_radio_led_ctrl()` sets the stored GPIO descriptor high or low when present.
- `brcms_led_brightness_set()` is the LED subsystem callback and uses `container_of()` to recover `struct brcms_info` from `wl->led_dev`.
- `brcms_led_register()` locates the radio LED GPIO, requests it with `gpiochip_request_own_desc()`, fills `wl->radio_led.name`, configures `wl->led_dev`, and registers with `led_classdev_register()`.
- `brcms_led_unregister()` unregisters the LED class device when registered and frees the owned GPIO descriptor when present.

## Control Flow

Registration reads chipcommon GPIO access from `wl->wlc->hw->d11core->bus->drv_cc` and SPROM GPIO LED bytes from `bus->sprom`. It scans `gpio0` through `gpio3` looking for a behavior value equal to `BRCMS_LED_RADIO`. If the selected SPROM byte has the active-low bit set, it requests the descriptor with `GPIO_ACTIVE_LOW`; otherwise it uses active-high. If no radio LED is described, registration returns `-ENODEV`.

After a GPIO is found, the code requests ownership as `"radio on"` with initial low output, names the LED as `brcmsmac-<wiphy>:radio`, assigns mac80211's radio LED trigger name as the default trigger, and registers the LED under the wiphy device. Brightness changes are then reduced to a boolean GPIO write. Unregister reverses the LED classdev and GPIO descriptor allocations.

## Dependencies

The file depends on mac80211 for LED trigger naming, BCMA chipcommon for GPIO controller access, Linux GPIO descriptor APIs, Linux LED class APIs through `mac80211_if.h`, and brcmsmac internal structures from `pub.h`, `main.h`, and `led.h`. Logging uses `wiphy_err()` and `wiphy_info()`.

## Integration Points

`mac80211_if.c` calls `brcms_led_register()` after a successful BCMA/mac80211 attach and calls `brcms_led_unregister()` during device removal when common state still exists. `struct brcms_info` owns both `radio_led` and `led_dev`, so no separate allocation is needed. The default LED trigger comes from `ieee80211_get_radio_led_name(wl->pub->ieee_hw)`, linking the GPIO-backed LED to mac80211 radio state changes.

## Risks

- If `led_classdev_register()` fails after `gpiochip_request_own_desc()` succeeds, this function returns the error without freeing the GPIO descriptor in the local error path; later cleanup depends on `brcms_led_unregister()` being reached with `radio_led.gpiod` still set.
- The brightness callback treats any nonzero `enum led_brightness` as on, so it is binary and does not support graded brightness.
- The implementation assumes SPROM GPIO LED values correctly match the BCMA GPIO numbering.
- Optional compilation through `CONFIG_BRCMSMAC_LEDS` means callers must tolerate `-ENOTSUPP` stubs from the header when LED support is disabled.

## Test and Build Signals

Build coverage requires `CONFIG_BRCMSMAC_LEDS` plus GPIO descriptor, GPIO chip, BCMA, mac80211, and LED class support. Runtime signals include successful radio LED discovery from SPROM, GPIO descriptor request, LED class device registration, default trigger operation, visible GPIO state changes on radio LED brightness updates, and clean unregister without descriptor leaks or double-free behavior.
