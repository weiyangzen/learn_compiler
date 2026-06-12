# Research: sources/linux/drivers/net/wireless/realtek/rtw88/regd.h

## Purpose

`regd.h` declares the public regulatory-domain interface for `rtw88` and records legacy channel-plan/country-code constants used by the driver. It lets registration, PHY, and chip code interact with regulatory state without depending on the implementation details in `regd.c`.

## Important APIs/Data Structures

- `enum rtw_chplan_id` lists Realtek channel-plan IDs, including world, FCC, ETSI, MKK, IC, KCC, ACMA, Chile, and vendor-defined plans.
- `struct country_code_to_enum_rd` pairs a numeric country code with an ISO country name string.
- `enum country_code_type` records broad regulatory families used by older channel-plan logic.
- `rtw_regd_init()`, `rtw_regd_hint()`, `rtw_regd_get()`, `rtw_regd_has_alt()`, and `rtw_regd_srrc()` are the exported regulatory helper surface.
- Compatibility aliases map `IEEE80211_CHAN_NO_IBSS` and `IEEE80211_CHAN_PASSIVE_SCAN` to `IEEE80211_CHAN_NO_IR`.

## Control Flow

The header has no executable flow. It establishes the call order contract: `rtw_regd_init()` is called before `ieee80211_register_hw()`, `rtw_regd_hint()` after registration, and `rtw_regd_get()`/`rtw_regd_has_alt()` during later PHY power-limit selection.

## Dependencies

The declarations depend on `struct rtw_dev` being visible to including code, normally through `main.h` or other driver headers. The compatibility macros depend on mac80211/cfg80211 channel flag definitions.

## Integration Points

Core hardware registration includes this header to initialize regulatory handling. PHY power code uses `rtw_regd_get()` and `rtw_regd_has_alt()` when choosing per-channel/per-rate power limits. Chip-specific code can call `rtw_regd_srrc()` for region-specific behavior.

## Risks

- The channel-plan enums are easy to confuse with the newer `RTW_REGD_*` domain IDs used in `regd.c`; they are related concepts but not interchangeable.
- Changing exported prototypes affects multiple driver layers and external module linkage.
- Compatibility macros should stay aligned with kernel regulatory semantics; stale aliases could hide API migration issues.

## Test/Build Signals

Compile success across files including `regd.h` validates declarations and type visibility. Runtime coverage comes indirectly through successful device registration, regulatory hints, tx-power setup, and region-specific behavior.
