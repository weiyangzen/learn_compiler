# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_n.h

## Purpose

`phy_n.h` is the interface and register map for the b43 driver's Broadcom 802.11n N-PHY support. It names the N-PHY register addresses, bit masks, table-related control registers, revision-specific aliases, B-mode compatibility registers, calibration state structures, channel specification data, and the exported N-PHY operations object.

The file is declarative: it does not execute hardware operations itself, but every N-PHY implementation file that programs, calibrates, or reads N-PHY state relies on these constants and state layouts.

## Important APIs/Data Structures

- `B43_NPHY_*` register macros map logical N-PHY functions to `B43_PHY_N(offset)` addresses. Major groups cover baseband configuration, channel control, per-core gain and clip thresholds, RF control, table access, TX power control, AFE sequencing, carrier sense, radar/energy detect, antenna diversity, and PAPD-related registers.
- Bitfield masks such as `B43_NPHY_BBCFG_RSTCCA`, `B43_NPHY_RFCTL_CMD_*`, `B43_NPHY_C*_CGAINI_*`, and `B43_NPHY_TXPCTL_INIT_*` define register-level control fields used by code that composes or patches PHY values.
- Revision aliases such as `B43_NPHY_REV3_*` and `B43_NPHY_REV7_*` document address layout differences across N-PHY revisions.
- `enum b43_nphy_spur_avoid` models spur-avoidance policy: disabled, automatic, or forced.
- `struct b43_chanspec` stores a center frequency and `enum nl80211_channel_type`, providing the cached identity for calibration state.
- `struct b43_phy_n_iq_comp`, `struct b43_phy_n_rssical_cache`, and `struct b43_phy_n_cal_cache` hold IQ/RSSI/TX calibration coefficients and saved radio/PHY register sets for 2 GHz and 5 GHz bands.
- `struct b43_phy_n_txpwrindex` stores per-core TX power index state plus related radio gain, baseband multiplier, IQ compensation, and local oscillator compensation values.
- `struct b43_phy_n_pwr_ctl_info` stores idle TSSI values for 2 GHz and 5 GHz.
- `struct b43_phy_n` is the main N-PHY private state block. It tracks antenna selection, chain masks, calibration progress, mute and hang-avoid flags, PAPD offsets, TX power control state, cached per-rate power (`struct b43_ppr tx_pwr_max_ppr`), saved TX/RX calibration registers, classifier/clip state, spur avoidance, IPA state, cached channel specs, and calibration caches.
- `extern const struct b43_phy_operations b43_phyops_n` exports the N-PHY operation table to the broader b43 PHY dispatch layer.

## Control Flow

This header contributes compile-time definitions rather than runtime flow. Runtime code includes it, then:

1. Chooses register addresses and masks by N-PHY revision and feature path.
2. Reads or writes PHY registers through common b43 PHY access helpers using `B43_NPHY_*` offsets.
3. Persists calibration and TX power state in `struct b43_phy_n` between initialization, channel changes, recalibration, and power-limit updates.
4. Uses `b43_phyops_n` as the N-PHY implementation hook set registered with the common b43 PHY layer.

## Dependencies

- Includes `phy_common.h` for PHY address macros such as `B43_PHY_N()` and common PHY declarations.
- Includes `ppr.h` because `struct b43_phy_n` embeds `struct b43_ppr`.
- Uses kernel/mac80211 types through included headers, notably `u8`, `u16`, `u32`, `s8`, `s16`, `s32`, `bool`, and `enum nl80211_channel_type`.
- Forward-declares `struct b43_wldev` and `struct b43_phy_operations`.

## Integration Points

- N-PHY implementation code uses this file as the canonical register namespace for initialization, calibration, TX power control, channel switching, RSSI handling, and RF control programming.
- `radio_2055.h` and channel table data integrate with this header through `struct b43_phy_n_sfo_cfg` from table-related N-PHY headers and the N-PHY channel programming path.
- The common b43 device state embeds or references `struct b43_phy_n` for PHY-specific private state.
- `ppr.c` provides helper operations for `tx_pwr_max_ppr`, which is part of N-PHY TX power recalculation.

## Risks

- The file encodes hardware register contracts; an incorrect address, alias, mask, or shift can silently misprogram RF/PHY hardware.
- Revision-specific aliases reuse offsets differently. Callers must choose the correct macro family for the active N-PHY revision.
- `struct b43_phy_n` is broad mutable driver state. Adding fields or changing semantics can affect calibration caching, TX power behavior, and channel-switch correctness.
- Several values represent hardware calibration state with limited local validation. Bugs can show up only on specific board revisions, bands, channel widths, or antenna-chain configurations.

## Test/Build Signals

- Since this is a header-only contract file, build failures in files that include it are the primary immediate signal for type, macro, or structure breakage.
- Functional signals require hardware-oriented testing: N-PHY device probe, channel switching, association on 2 GHz and 5 GHz, TX power recalculation, RSSI calibration, and suspend/resume paths that preserve calibration state.
