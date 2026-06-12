# Research: sources/linux/drivers/net/wireless/ath/ath5k/mac80211-ops.c

## Purpose

`mac80211-ops.c` implements the `struct ieee80211_ops` callback table that exposes ath5k to mac80211. It handles TX submission, virtual interface add/remove, channel and power configuration, BSS state changes, multicast/filter programming, hardware key setup, scan LED state, statistics, WME queue configuration, TSF operations, survey reporting, coverage class, antenna selection, and ring parameter control.

## Important APIs/Data Structures

- `const struct ieee80211_ops ath5k_hw_ops` is the exported callback table used when allocating `ieee80211_hw`.
- TX path: `ath5k_tx()` validates the skb queue mapping and calls `ath5k_tx_queue()`.
- Interface lifecycle: `ath5k_add_interface()` and `ath5k_remove_interface()` manage `ah->nvifs`, AP/adhoc/mesh counts, beacon buffers, BSSID masks, opmode, and local address programming.
- Configuration: `ath5k_config()`, `ath5k_bss_info_changed()`, and `ath5k_conf_tx()` translate mac80211 changes into channel, txpower, retry, slot time, beacon, association, and queue property updates.
- Filtering: `ath5k_prepare_multicast()` builds the 64-bit multicast hash and `ath5k_configure_filter()` maps FIF flags and opmode into hardware RX filters.
- Crypto: `ath5k_set_key()` validates cipher support and delegates key cache operations to common ath helpers.
- TSF/survey/antenna/ring helpers expose hardware state through mac80211 APIs.
- Shared state lives in `struct ath5k_hw`, `struct ath5k_vif`, `struct ath_common`, and mac80211 structures such as `ieee80211_vif`, `ieee80211_conf`, `ieee80211_bss_conf`, and `ieee80211_key_conf`.

## Control Flow

Most callbacks take `ah->lock` before changing hardware-visible state. Adding an interface validates supported interface types, enforces the ad-hoc limitation and beacon-buffer count, assigns beacon slots for AP/adhoc/mesh, programs the local MAC address, and updates BSSID mask/opmode. Removal frees the beacon buffer, clears the slot, decrements type counters, and recomputes opmode.

Configuration callbacks react to mac80211 change masks. Channel changes call `ath5k_chan_set()`, power changes update the half-dBm txpower limit, retry changes refresh every queue, and BSS changes update BSSID/AID, beacon interval, ERP slot time, association LED/filter state, beacon contents, and beacon timer configuration.

RX filtering starts with required unicast/broadcast/multicast filters, preserves PHY error filters, expands mac80211 FIF flags, adds mode-specific probe/beacon/control/promiscuous bits, handles multiple STA interfaces, writes hardware RX and multicast filters, and caches the resulting flags.

Key setup rejects unsupported hardware crypto cases, especially management RX keys and IBSS group TKIP/CCMP, then calls `ath_key_config()` or `ath_key_delete()` and sets mac80211 flags so IV/MMIC or management TX handling stays in software where needed.

The final `ath5k_hw_ops` table wires these callbacks plus emulated channel-context helpers, start/stop functions from base code, and ring parameter operations.

## Dependencies

- Includes `<net/mac80211.h>`, `<linux/unaligned.h>`, `ath5k.h`, `base.h`, and `reg.h`.
- Calls many ath5k subsystems outside this file: TX queues, beacon code, channel reset, queue property/reset APIs, PCU BSSID/RX filter/TSF helpers, GPIO LED state, key cache helpers, and cycle counter helpers.
- Uses mac80211 constants and callback contracts, including interface types, BSS change masks, FIF flags, cipher suite IDs, survey flags, and queue params.
- Uses `mutex_lock()`, `spin_lock_bh()`, and atomic interface iteration APIs.

## Integration Points

- `pci.c` and the AHB bus path pass `ath5k_hw_ops` to `ieee80211_alloc_hw()`.
- mac80211 invokes these callbacks for all driver-visible wireless operations.
- PCU functions in `pcu.c` implement BSSID, RX filter, TSF, coverage class, and timing updates requested here.
- DMA/TX queue/base code handles actual skb queuing and hardware queue programming after `ath5k_tx()` and `ath5k_conf_tx()`.
- LED code and GPIO hardware LED state reflect scan and association transitions.

## Risks

- Multi-interface rules are constrained: only one ad-hoc interface is allowed, and AP/adhoc beacon slots are bounded by `ATH_BCBUF`.
- Filter programming intentionally enables broad promiscuous/control/beacon behavior in some cases; this can affect receive load and privacy expectations.
- Lock ordering with mutexes, spinlocks, and atomic interface iteration must stay compatible with mac80211 callback context.
- Hardware crypto support is partial; incorrect acceptance of a cipher/key type can break security or connectivity.
- `ath5k_set_antenna()` changes antenna mode without taking `ah->lock`, unlike most configuration callbacks.

## Test/Build Signals

- Build coverage should track mac80211 API signature changes, especially callback parameters such as `radio_idx` and `link_id`.
- Functional tests should cover STA, AP, mesh, and IBSS add/remove; multi-VIF filters; association/disassociation; scanning; beacon update; WME queue changes; and ring-size changes.
- Crypto tests should cover WEP, TKIP, CCMP with and without hardware AES support, management keys, and IBSS RSN group keys.
- Survey/statistics validation should compare cycle counter updates and MIB-derived counters against expected traffic.
