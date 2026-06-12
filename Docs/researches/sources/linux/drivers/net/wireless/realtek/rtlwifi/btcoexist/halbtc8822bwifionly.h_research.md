# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8822bwifionly.h

## Purpose

This header declares the RTL8822B Wi-Fi-only hardware configuration and antenna switching functions. It is the small public interface for the matching C file.

## Important APIs/Data Structures

- `ex_hal8822b_wifi_only_hw_config()` initializes Wi-Fi-only register state.
- `ex_hal8822b_wifi_only_scannotify()` updates antenna state during scans.
- `ex_hal8822b_wifi_only_switchbandnotify()` updates antenna state during band changes.
- `hal8822b_wifi_only_switch_antenna()` is the direct helper for band-specific antenna selection.
- All APIs operate on `struct wifi_only_cfg`, which is defined in the shared coexistence header.

## Control Flow

- The header has no runtime control flow.
- It defines the call surface used by shared dispatch code to initialize hardware and update antenna selection when `is_5g` changes.
- The include guard `__INC_HAL8822BWIFIONLYHWCFG_H` prevents duplicate declarations.

## Dependencies

- Requires prior visibility of `struct wifi_only_cfg` and `u8`, typically through `halbt_precomp.h` or `halbtcoutsrc.h`.
- The implementation depends on the inline Wi-Fi-only BB register setter from `halbtcoutsrc.h`.

## Integration Points

- Included through the btcoexist precompiled header path for compile-time access to the RTL8822B Wi-Fi-only function declarations.
- Paired with `halbtc8822bwifionly.c`, which implements all declared functions.
- Intended for use by the Wi-Fi-only path in the rtlwifi BT coexistence wrapper layer.

## Risks

- Prototype drift between this header and the implementation would break dispatch builds.
- The header does not document the meaning of `is_5g`; callers must preserve the convention that nonzero means 5 GHz.
- Any caller that invokes these functions before `wifi_only_cfg.adapter` is bound will crash in the implementation.

## Test/Build Signals

- Build signal: include users should resolve all prototypes without implicit declaration warnings.
- Runtime signal: calls from scan and switch-band notify paths should reach the implementation and program the expected antenna register field.
