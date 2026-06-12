# Research: sources/linux/drivers/net/wireless/realtek/rtw89/regd.c

## Purpose

`regd.c` implements Realtek rtw89 regulatory-domain handling. It maps ISO alpha-2 country codes to Realtek transmit-power regulatory domains, initializes policy bitmaps from built-in or firmware-supplied regulatory data, applies ACPI overrides for UNII-4 and 6 GHz operation, responds to cfg80211 regulatory notifications, and recalculates 6 GHz transmit-power constraints from connected BSS information.

The file is the bridge between kernel wireless regulatory state and chip-specific power programming. Its final side effect after a regulatory change is usually `rtw89_core_set_chip_txpwr()`, which pushes the selected regulatory domain, 6 GHz power type, and TPE-derived constraints into the chip power logic.

## Important APIs and Data Structures

- `COUNTRY_REGD()` initializes `struct rtw89_regd` entries with alpha-2 code, per-band `txpwr_regd[]` values, and `func_bitmap` feature bits.
- `rtw89_ww_regd` is the fallback worldwide regulatory entry for unknown or roaming countries.
- `rtw89_regd_map[]` is the built-in country table. `rtw89_regd_setup()` can replace it with firmware element data from `rtwdev->fw.elm_info.regd`.
- `rtw89_alpha2_list_eu[]` expands the ACPI pseudo-country `"EU"` into individual ETSI-region country codes for 6 GHz policy handling.
- `rtw89_regd_get_string()` returns a printable name for `enum rtw89_regulation_type`.
- `rtw89_regd_setup()` initializes `rtwdev->regulatory.ctrl`, default 6 GHz power state, ACPI regulatory-rule state, UNII-4 policy, 6 GHz policy, and `wiphy->reg_notifier`.
- `rtw89_regd_init_hint()` applies the efuse country code when the chip is not worldwide-roaming.
- `rtw89_reg_6ghz_recalc()` recalculates per-device 6 GHz power type and transmit power envelope state for a `struct rtw89_vif_link`.

## Control Flow

Setup begins in `rtw89_regd_setup()`. The function selects either firmware-provided regulatory mappings or the static `rtw89_regd_map[]`, sets the default 6 GHz power type, evaluates ACPI regulatory-rule overrides, verifies that `rtwdev->hw->wiphy` exists, then runs UNII-4 and 6 GHz setup before installing `rtw89_regd_notifier()`.

UNII-4 setup first checks for a 5 GHz supported band. If the chip lacks UNII-4 support, the function reduces `sband->n_channels` by `RTW89_5GHZ_UNII4_CHANNEL_NUM`. If the chip supports it, all countries are initially blocked in `regulatory->block_unii4`, then ACPI DSM results selectively clear the US and CA block bits.

6 GHz setup first checks chip band support and the ACPI 6 GHz disable DSM. If disabled, the code removes the 6 GHz `wiphy` band and frees its iftype data. If enabled, it evaluates three policy layers: general block/allow lists, standard-power support for US/CA, and VLP support for US/CA. General policy supports ACPI `"EU"` expansion through `rtw89_alpha2_list_eu`.

`rtw89_regd_init_hint()` runs after efuse parsing. A non-worldwide efuse country makes the regulatory domain programmed, sets strict regulatory flags, ignores later country IEs, and sends `regulatory_hint()` with the chip alpha-2 code. Worldwide chips leave the stack-selected domain in control.

`rtw89_regd_notifier()` is called by cfg80211. It locks the `wiphy`, leaves power-save mode, updates `rtwdev->regulatory.regd` unless efuse programming fixed it, applies UNII-4, 6 GHz, TAS, and antenna-gain policies, then calls `rtw89_core_set_chip_txpwr()`.

6 GHz recalculation is link-aware. `rtw89_reg_6ghz_recalc()` first maps the link's mac80211 `bss_conf->power_type` into `RTW89_REG_6GHZ_POWER_*`, rejects blocked VLP/SP cases, recomputes the device-wide selected 6 GHz power type across active links, then recalculates TPE constraints only after the power type is known. A changed result triggers chip TX power reprogramming.

## Dependencies

The file includes local rtw89 headers `acpi.h`, `debug.h`, `ps.h`, and `util.h`. It depends on rtw89 core structures stored in `rtwdev->regulatory`, `rtwdev->fw.elm_info`, `rtwdev->efuse`, `rtwdev->tas`, `rtwdev->ant_gain`, and `rtwdev->chip`.

Kernel wireless dependencies include `struct wiphy`, `struct regulatory_request`, `struct ieee80211_supported_band`, `struct ieee80211_bss_conf`, cfg80211/mac80211 regulatory constants, `regulatory_hint()`, `wiphy_lock()`, `wiphy_to_ieee80211_hw()`, and RCU access to BSS configuration. Utility dependencies include bitmaps, `test_bit()/set_bit()/clear_bit()`, `u8_get_bits()`, `u8_encode_bits()`, `min()`, `memcmp()`, and `kfree()`.

ACPI policy handling depends on `rtw89_acpi_evaluate_dsm()` and the DSM result layouts for UNII-4, 6 GHz disable, 6 GHz block policy, 6 GHz SP, 6 GHz VLP, and regulatory-rule override. Transmit-power application depends on `rtw89_core_set_chip_txpwr()`.

## Integration Points

- cfg80211 integration: installs `wiphy->reg_notifier`, receives alpha-2 changes, adjusts regulatory flags, disables channels through `IEEE80211_CHAN_DISABLED`, and may remove the 6 GHz band entirely at setup.
- efuse integration: `rtw89_regd_init_hint()` uses `rtwdev->efuse.country_code` to decide whether the chip has a fixed country domain.
- firmware integration: `rtw89_regd_setup()` consumes optional regulatory map data from firmware element parsing.
- ACPI integration: DSM calls control UNII-4, 6 GHz availability, SP/VLP country policy, and UK/ETSI regulatory-rule behavior.
- power-control integration: notifier and 6 GHz recalculation call `rtw89_core_set_chip_txpwr()` after state changes.
- rtw89 multi-link/channel integration: 6 GHz TPE and power selection iterate `rtw89_for_each_rtwvif()` and `rtw89_vif_for_each_link()` and inspect each link's channel context.

## Risks

- Regulatory table edits are high impact. A wrong alpha-2 mapping or per-band `RTW89_*` domain can cause incorrect transmit power or incorrectly enable restricted bands.
- Unknown countries intentionally fall back to worldwide. New policy code must preserve this conservative behavior and avoid using `RTW89_REGD_MAX_COUNTRY_NUM` as a valid country-table index.
- ACPI policy memory is freed manually. Any new early return after `res.u.policy_*` assignment must preserve `kfree()` behavior.
- `wiphy->bands[NL80211_BAND_6GHZ]` can be set to `NULL` and freed during setup. Later code must tolerate a missing 6 GHz band.
- The 6 GHz TPE calculation depends on mac80211 parsed TPE ABI fields and unit conversions. Incorrect category selection, PSD-to-EIRP conversion, or minimum constraint handling can misprogram power.
- Notifier execution leaves power save and holds the wiphy lock. New operations here should avoid sleeping patterns or lock ordering that conflict with cfg80211/mac80211 callbacks.
- Multi-link aggregation selects default power when active 6 GHz links disagree. Changes around `count` or `sel` handling can silently alter device-wide power policy.

## Test and Build Signals

- Basic build coverage should compile this file with `acpi.h`, regulatory enums, 6 GHz power enums, and mac80211 parsed TPE structures; mismatched enum sizes are guarded by `static_assert()` checks.
- Boot/probe logs under `RTW89_DBG_REGD` should show selected country mappings, ACPI UNII-4 and 6 GHz policy evaluations, and 6 GHz allow/deny decisions.
- Efuse-country tests should confirm non-worldwide devices set strict regulatory flags, ignore country IEs, and call `regulatory_hint()` with the programmed alpha-2 code.
- Regulatory-notifier tests should cover user-initiated alpha-2 changes, AP country IE changes on worldwide devices, and no alpha-2 override on programmed devices.
- Band-policy tests should verify UNII-4 channels are disabled or retained as expected for US/CA ACPI policy, and that 6 GHz bands/channels are removed or disabled for unsupported, blocked, or N/A domains.
- 6 GHz association tests should cover VLP, LPI, SP, default/unknown power type, blocked VLP/SP policies, TPE EIRP and PSD inputs, invalid low constraints, and multiple active links with matching and mismatched power types.
