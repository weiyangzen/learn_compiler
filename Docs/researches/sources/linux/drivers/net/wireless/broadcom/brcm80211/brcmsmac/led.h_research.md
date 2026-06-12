# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.h

## Purpose

`led.h` declares the small LED integration surface for brcmsmac. It provides the radio LED holder structure and conditionally exposes real registration functions or no-op/error stubs depending on `CONFIG_BRCMSMAC_LEDS`.

## Important APIs and Data Structures

- `struct brcms_led` stores a fixed-size LED name buffer and an owned `struct gpio_desc *` for the radio LED GPIO.
- `brcms_led_register(struct brcms_info *wl)` registers the radio LED when LED support is enabled; otherwise the inline stub returns `-ENOTSUPP`.
- `brcms_led_unregister(struct brcms_info *wl)` releases LED resources when enabled; otherwise the inline stub is a no-op.

## Control Flow

The header uses compile-time selection. With `CONFIG_BRCMSMAC_LEDS`, callers link to the implementations in `led.c`. Without that option, calls remain valid but registration reports unsupported and unregister does nothing. This lets `mac80211_if.c` call the LED hooks unconditionally around probe/remove without spreading preprocessor checks into the attach flow.

## Dependencies

The header forward-declares `struct gpio_desc` and relies on `struct brcms_info` being visible as a compatible forward declaration or prior include at call sites. The disabled stub uses `-ENOTSUPP`, so consumers must include this header in contexts where errno constants are already available through surrounding Linux headers.

## Integration Points

`struct brcms_info` in `mac80211_if.h` embeds `struct brcms_led radio_led` and an LED class device. `mac80211_if.c` invokes the public hooks during BCMA probe and remove. `led.c` fills the structure with GPIO and name data when the feature is compiled in.

## Risks

- The `-ENOTSUPP` stub requires errno definitions from the including translation unit; a new isolated include site could fail if it lacks Linux errno headers indirectly.
- The header hides LED support behind compile-time selection, so runtime behavior differs substantially between configurations even though callers use the same API.
- The fixed 32-byte name buffer must remain large enough for generated names based on wiphy names.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_BRCMSMAC_LEDS`. Runtime validation differs by configuration: enabled builds should register and unregister a GPIO-backed LED, while disabled builds should ignore unregister and return `-ENOTSUPP` from register without affecting device attach success.
