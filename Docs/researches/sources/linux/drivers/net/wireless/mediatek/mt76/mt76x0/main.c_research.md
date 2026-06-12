# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/main.c

## Purpose
This file implements common mac80211 configuration callbacks for MT76x0: channel changes, SAR power updates, transmit-power changes, and monitor-mode RX filter updates.

## Important APIs/data structures
Exported functions are `mt76x0_set_channel()`, `mt76x0_set_sar_specs()`, and `mt76x0_config()`. They operate on `struct mt76_phy`, `struct ieee80211_hw`, `struct mt76x02_dev`, `struct cfg80211_sar_specs`, and mac80211 `changed` flags. Key state includes `dev->mphy.chandef`, `dev->txpower_conf`, `dev->mt76.rxfilter`, `dev->dfs_pd.dfs_tasklet`, and `MT76_STATE_RUNNING`.

## Control flow
`mt76x0_set_channel()` disables pre-TBTT handling, disables DFS tasklet on MMIO devices, programs the PHY channel, resets MAC CCA state, initializes EDCCA, reinitializes DFS parameters on MMIO devices, re-enables the tasklet, and re-enables pre-TBTT handling.

`mt76x0_set_sar_specs()` locks the mt76 mutex, validates the current channel definition, initializes SAR power, computes SAR-limited configured power, and reapplies PHY txpower if the radio is running. `mt76x0_config()` updates channel bookkeeping before locking, then handles power changes and monitor-mode filter changes under the mutex.

## Dependencies
The file depends on `mt76x0.h`, mac80211/cfg80211 configuration flags, mt76 SAR helpers, mt76 channel update helpers, mt76x02 DFS/EDCCA/MAC helpers, and `mt76x0_phy_set_channel()`/`mt76x0_phy_set_txpower()` from `phy.c`.

## Integration points
`pci.c` wires `mt76x0_config()` and `mt76x0_set_sar_specs()` into `ieee80211_ops`; mt76 driver ops point `.set_channel` at `mt76x0_set_channel()`. These functions are called by mac80211 during channel switch, regulatory/SAR updates, power-level changes, and monitor-mode toggles.

## Risks
Channel changes interact with DFS tasklet and pre-TBTT state; incorrect ordering can race with radar detection or beacon timing. `mt76x0_set_sar_specs()` returns `-EINVAL` if the current chandef is invalid, so callers need a valid channel context. Monitor-mode logic toggles `MT_RX_FILTR_CFG_PROMISC`; inversion mistakes here would break packet visibility or filtering.

## Test/build signals
Runtime signals include successful channel switching, DFS operation on MMIO devices, correct SAR-limited txpower reporting, monitor mode seeing expected frames, and no lockdep warnings around mt76 mutex usage. Build signals include successful linkage of exported common callbacks into bus-specific drivers.
