# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/led.h

## Purpose
`led.h` declares the RTL8192EE LED control interface. It provides a small public surface for direct software LED on/off operations and high-level LED action dispatch.

## Important APIs/Data Structures
- `rtl92ee_sw_led_on(struct ieee80211_hw *hw, enum rtl_led_pin pin)`.
- `rtl92ee_sw_led_off(struct ieee80211_hw *hw, enum rtl_led_pin pin)`.
- `rtl92ee_led_control(struct ieee80211_hw *hw, enum led_ctl_mode ledaction)`.
- The interface relies on external `enum rtl_led_pin` and `enum led_ctl_mode` definitions.

## Control Flow
This header does not execute code. It documents that higher-level code should normally enter through `rtl92ee_led_control()`, while the raw on/off helpers can be used when a caller already selected the physical LED pin.

## Dependencies
- Requires `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode` from shared rtlwifi/mac80211 headers included before this header.
- Implemented by `led.c`.

## Integration Points
- Included by `hw.c` for initialization, media-status, and power-state LED updates.
- Included by `led.c` for prototype consistency.
- The public dispatcher is wired into the chip operation table through the broader RTL8192EE integration code.

## Risks
- The header does not expose capability information, so callers cannot know from the interface that only one LED pin is materially implemented in `led.c`.
- Direct on/off helpers can bypass RF-off filtering performed by `rtl92ee_led_control()`.

## Test/Build Signals
- Compilation checks that all declared functions are defined with matching signatures in `led.c`.
- No standalone tests are declared in the header.
