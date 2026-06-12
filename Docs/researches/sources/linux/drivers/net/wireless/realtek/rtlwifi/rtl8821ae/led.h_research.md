# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.h

## Purpose

`led.h` declares the RTL8821AE/RTL8812AE LED-control interface implemented by `led.c`. It exposes chip-specific software LED on/off routines and the higher-level `rtl8821ae_led_control()` policy entry point used by the hardware operations layer.

## Important APIs/Data Structures

- `rtl8821ae_sw_led_on()` and `rtl8821ae_sw_led_off()` control RTL8821AE LED pins selected by `enum rtl_led_pin`.
- `rtl8812ae_sw_led_on()` and `rtl8812ae_sw_led_off()` control RTL8812AE LED pins selected by `enum rtl_led_pin`.
- `rtl8821ae_led_control()` accepts an `enum led_ctl_mode` action and applies the driver LED policy before dispatching to the chip-specific routines.
- All functions operate on `struct ieee80211_hw *hw`, using driver-private state reachable through `rtl_priv(hw)`.

## Control Flow

This header has no executable control flow. It defines two levels of LED access: direct chip-specific on/off helpers and a policy-level control function. Code that already knows the hardware type can call direct helpers, while normal driver control should call `rtl8821ae_led_control()` so RF-off filtering and action-to-on/off mapping are applied.

## Dependencies

- The header relies on prior declarations of `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode` from shared rtlwifi/mac80211 headers.
- It is guarded by `__RTL8821AE_LED_H__`.
- Implementations depend on register definitions from `reg.h` and shared rtlwifi helpers, but those are intentionally not included here.

## Integration Points

- Included by `led.c` for prototypes and by `hw.c` so MAC initialization can refresh LED state using chip-specific helpers.
- `rtl8821ae_led_control()` is the function suitable for assignment to the driver config/ops LED callback.
- The direct `rtl8812ae_*` and `rtl8821ae_*` helpers support shared code paths that handle both RTL8812AE and RTL8821AE from the same driver directory.

## Risks

- Direct helper declarations make it easy for callers to bypass the policy checks in `rtl8821ae_led_control()`.
- The header does not encode which LED pins are meaningful for each chip; unsupported pins are handled only at runtime.
- Because enum definitions live elsewhere, prototype correctness depends on include ordering in translation units that include this file.

## Test/Build Signals

- Compile/link checks should ensure all five declared symbols are defined by `led.c`.
- Integration testing should verify callers prefer `rtl8821ae_led_control()` for high-level LED actions and reserve direct helpers for hardware refresh paths that already account for chip type.
- Runtime testing should validate visible LED state across power/link actions and both hardware types.
