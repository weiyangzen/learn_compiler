# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.c

## Purpose
This file implements brcmsmac channel, country, regulatory, and transmit-power limit handling. It maps SROM/default country data to regulatory domains, computes per-rate power limits, validates chanspecs, applies cfg80211 regulatory flags, and updates hardware channel settings.

## Important APIs/Data Structures
Static regulatory data includes `brcms_regdom_x2`, locale MIMO power tables, `struct locale_mimo_info`, `struct country_info`, `struct brcms_regd`, and `struct brcms_cm_info`. Public APIs include `brcms_c_channel_mgr_attach()`, `brcms_c_channel_mgr_detach()`, `brcms_c_channel_set_chanspec()`, `brcms_c_channel_reg_limits()`, `brcms_c_valid_chanspec_db()`, and `brcms_c_regd_init()`.

## Control Flow
Attach allocates `brcms_cm_info`, reads SROM country code, validates it for cfg80211 hints, chooses a matching world regulatory domain or default X2 domain, saves default country strings, and applies country-dependent driver mode updates. Channel setting computes regulatory TX limits, applies local constraints, toggles gmode for no-OFDM channels, then calls `brcms_b_set_chanspec()`. Regulatory init disables PHY-unsupported channels, installs `brcms_reg_notifier`, applies a custom strict domain, marks radar/passive channels, and opens beaconing where allowed. The notifier updates flags on regulatory requests, disables radio if no channels remain, and handles Japan channel 14 wide-filter behavior.

## Dependencies
It depends on cfg80211/mac80211 regulatory APIs, brcms PHY channel support, main driver state, protection/gmode/nmode helpers, STF updates, shared band state, and D11/PHY power-limit data structures.

## Integration Points
The channel manager is attached to `wlc->cmi` and feeds both cfg80211 regulatory state and low-level hardware channel programming. It bridges SROM country data, wiphy channel flags, PHY supported channel vectors, and brcms hardware TX power tables.

## Risks
Regulatory logic is compliance-sensitive. Incorrect country validation, DFS/radar flag handling, or NO_IR clearing can enable disallowed operation. TX power math uses quarter-dBm units and antenna gain deltas, so unit mistakes affect conducted power. `brcms_c_channel_reg_limits()` assumes a valid current mac80211 channel and locale table. Chanspec validation is structural and does not by itself enforce all regulatory combinations.

## Test/Build Signals
Build validates cfg80211/regulatory and PHY helper dependencies. Runtime testing should cover 2.4 GHz and 5 GHz operation, DFS/radar channels, country IE updates, all-channels-disabled behavior, channel 14 Japan handling, no-OFDM channel gmode fallback, and TX power limits reaching `brcms_b_set_chanspec()`.
