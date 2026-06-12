# Research: sources/linux/drivers/net/wireless/realtek/rtw88/regd.c

## Purpose

`regd.c` implements `rtw88` regulatory-domain handling. It maps ISO alpha-2 country codes to internal Realtek transmit-power regulatory domains, initializes the kernel `wiphy` regulatory policy, reacts to cfg80211 regulatory requests, and exposes helpers used by PHY transmit-power code.

## Important APIs/Data Structures

- `rtw_reg_ww` is the worldwide fallback regulatory entry used when efuse does not provide a known country.
- `rtw_reg_map[]` maps country alpha-2 strings to separate 2.4 GHz and 5 GHz Realtek power-domain IDs such as FCC, ETSI, MKK, IC, CN, UK, and others.
- `rtw_regd_init()` installs the regulatory notifier and chooses initial state from efuse country code.
- `rtw_regd_hint()` sends a driver regulatory hint after hardware registration when the efuse country is programmed.
- `rtw_regd_notifier()` is the cfg80211 callback that accepts or ignores regulatory changes according to the current state.
- `rtw_regd_get()`, `rtw_regd_srrc()`, and `rtw_regd_has_alt()` are exported helpers for power-limit selection and region-specific behavior.
- `rtw_regd_alt[]` maps some specialized regulatory domains to fallback alternatives used when a table has no exact power-limit entry.

## Control Flow

Initialization starts in `rtw_regd_init()`: it looks up `rtwdev->efuse.country_code`, sets `RTW_REGD_STATE_PROGRAMMED` if the country is known or `RTW_REGD_STATE_WORLDWIDE` otherwise, configures strict/country-IE-ignore flags for programmed devices, initializes `rtwdev->regd` to worldwide, and applies hardware capability channel flags.

After `ieee80211_register_hw()`, `rtw_regd_hint()` calls `regulatory_hint()` for programmed devices. Later, cfg80211 calls `rtw_regd_notifier()`. The notifier builds `next_regd`, routes through the state handler table, and either ignores the request or updates `rtwdev->regd` under `rtwdev->mutex`. Accepted changes trigger `rtw_phy_adaptivity_set_mode()` and `rtw_phy_set_tx_power_level()` for the current channel.

The regulatory state machine has three handlers: worldwide accepts user changes into setting state, programmed accepts matching driver-originated hints only, and setting accepts user changes, returning to worldwide when the selected domain is `00`.

## Dependencies

This file depends on `main.h` for `struct rtw_dev`, `struct rtw_regd`, and efuse/hal state; `regd.h` for declarations; `debug.h` for logging; `phy.h` for adaptivity and transmit-power updates; and cfg80211/mac80211 types such as `wiphy`, `ieee80211_supported_band`, `regulatory_request`, and regulatory flags.

## Integration Points

`rtw_regd_init()` and `rtw_regd_hint()` are part of the hardware registration path. `rtw_regd_get()` is used by transmit-power limit selection to pick a band-specific regulatory domain. `rtw_regd_has_alt()` lets PHY table lookup fall back from specialized country domains to broader ones. `rtw_regd_srrc()` gives chip logic a concise check for China/SRRC-specific behavior.

## Risks

- Regulatory mappings are compliance-sensitive; an incorrect country-to-domain entry can select invalid power limits.
- State transitions deliberately ignore many requests. A regression here could either lock users into a wrong domain or allow country IE changes that the driver intended to suppress.
- `rtw_regd_has_alt()` indexes `rtw_regd_alt[regd]` without a local bounds check, so callers must pass a valid `regd < RTW_REGD_MAX`.
- Regulatory updates run under the device mutex only after the request is accepted; helper functions used before locking must remain read-only or otherwise safe.

## Test/Build Signals

Build signals include successful compilation against cfg80211/mac80211 regulatory APIs. Runtime signals include debug logs from `RTW_DBG_REGD`, successful regulatory hints for efuse-programmed devices, correct `iw reg get` behavior, expected channel flags for hardware without 80 MHz support, and transmit-power table selection across 2 GHz/5 GHz bands.
