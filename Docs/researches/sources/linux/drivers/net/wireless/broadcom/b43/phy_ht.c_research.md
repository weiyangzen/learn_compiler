# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_ht.c

## Purpose
`phy_ht.c` implements the b43 HT-PHY backend for 802.11n HT hardware. It initializes HT PHY tables and radio 2059, controls RF sequences, CCA/classifier state, B-PHY compatibility blocks, sampling/RSSI/TSSI support, TX power-control setup, spur avoidance, channel setup, RF kill, analog power, and the `b43_phyops_ht` operation table.

## Important APIs/data structures
The file exports only `const struct b43_phy_operations b43_phyops_ht`. Its local enum `ht_rssi_type` names RSSI/TSSI source selections. The state it updates is `struct b43_phy_ht` from `phy_ht.h`, especially saved RF control values, `tx_pwr_ctl`, per-core TX power indexes, baseband multiplier saves, and idle TSSI values. Major helpers include `b43_radio_2059_channel_setup()`, `b43_radio_2059_init()`, RF calibration helpers, `b43_phy_ht_force_rf_sequence()`, `b43_phy_ht_classifier()`, B-PHY reset/init helpers, sample playback helpers, RSSI polling, TX power-control setup, spur avoidance, and channel setup.

## Control flow
Allocation creates `struct b43_phy_ht`; preparation zeros it, enables TX power control by default, seeds per-core TX power indexes, and marks baseband multipliers unsaved. Init rejects non-BCMA buses, initializes HT tables, writes many PHY/table defaults, configures classifiers based on current band, resets CCA, forces RX/TX RF sequences with PA override saved/restored, initializes B-PHY support for 2 GHz, loads late tables, then disables/enables TX power control around idle TSSI and TSSI setup. Channel switching validates 2 GHz channels, looks up a radio 2059 channel table entry by center frequency, programs radio registers, writes PHY bandwidth registers, updates B-PHY band state, handles channel 14 OFDM disabling, applies TX power fixups, and updates spur avoidance through BCMA PLL controls. RF kill powers the 2059 radio back up and switches back to the current channel when unblocked.

## Dependencies
The file includes `b43.h`, `phy_ht.h`, `tables_phy_ht.h`, `radio_2059.h`, and `main.h`, plus Linux allocation helpers. It depends on HT table helpers (`b43_httab_*`), radio 2059 register definitions and init tables, BCMA clock/PMU APIs, cfg80211 channel state, and common b43 PHY/radio/MMIO/MAC helpers. HT support is explicitly constrained to `B43_BUS_BCMA`.

## Integration points
`b43_phyops_ht` supplies allocation, init, PHY maskset, radio access, RF kill, analog switch, channel switch, default channel, and TX-power callbacks to the common core. Channel setup integrates `tables_phy_ht` channel entries with radio 2059 programming and common `b43_switch_channel()` callers. The file uses common RF sequence, MAC frequency switch, PLL reset, and classifier mechanisms to bridge HT PHY behavior with the rest of the wireless core.

## Risks
The implementation contains several TODO/FIXME comments around calibration conditions, 5 GHz handling, bandwidth switching, and table constants. `b43_phy_ht_op_switch_channel()` currently rejects non-2 GHz operation even though the header and channel table types mention 5 GHz support. RF sequence forcing has a timeout path that logs but otherwise continues after restoring sequence mode. TX-power recalculation and adjustment callbacks are stubs returning done/no-op, so runtime power behavior depends on the setup path rather than adaptive recalculation. Register sequences are per-core and revision-sensitive.

## Test/build signals
Build should catch availability of BCMA, radio 2059, and HT table symbols. Runtime signals include no `HT-PHY is supported only on BCMA bus` error on supported devices, no radio rcal/rccal or RF sequence timeout logs, successful HT table upload, successful 2 GHz channel lookup, classifier state changing on channel 14, and association after RF kill unblock. Lack of adaptive TX power callback work is an expected current signal rather than a build failure.
