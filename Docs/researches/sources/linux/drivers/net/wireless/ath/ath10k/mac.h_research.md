# Research: sources/linux/drivers/net/wireless/ath/ath10k/mac.h

## Purpose

`mac.h` is the ath10k MAC-layer interface header. It exposes the functions that bind ath10k core state to mac80211 registration, virtual interface lookup, scanning, off-channel management transmission, beacon handling, TX scheduling, rfkill, and teardown. It also defines a small RFC1042/SNAP header structure and one inline helper for assigning sequence numbers to frames that mac80211 asks the driver to sequence.

## Important APIs/Data Structures

- `struct ath10k_generic_iter` carries an `ath10k` pointer and integer return value through mac80211 iterator callbacks.
- `struct rfc1042_hdr` models packed LLC/SNAP encapsulation fields used when classifying or constructing Ethernet-over-802.11 payloads.
- Lifecycle APIs: `ath10k_mac_create()`, `ath10k_mac_destroy()`, `ath10k_mac_register()`, and `ath10k_mac_unregister()`.
- Runtime helpers: `ath10k_get_arvif()`, `ath10k_mac_vif_chan()`, `ath10k_mac_ext_resource_config()`, and `ath10k_mac_rfkill_enable_radio()`.
- TX control APIs: global and per-vif lock/unlock helpers, pending TX push helpers, TXQ lookup, `ath10k_mac_wait_tx_complete()`, and `ath10k_drain_tx()`.
- Event handlers: scan finish/timeout, beacon and beacon-miss handling, TX pause handling, off-channel and management-over-WMI work handlers.
- `ath10k_tx_h_seq_no()` updates `ieee80211_hdr::seq_ctrl` from `ath10k_vif::tx_seq_no` when `IEEE80211_TX_CTL_ASSIGN_SEQ` is present.

## Control Flow

This header does not implement the MAC stack flow except for `ath10k_tx_h_seq_no()`. The exported declarations indicate the larger flow: core/bus code creates an `ath10k` instance, registers it with mac80211, responds to mac80211 and firmware events through these handlers, drains TX and stops work on shutdown, then unregisters and destroys the MAC object. The inline sequence helper checks mac80211 TX flags, initializes the per-vif sequence counter to `0x1000` when needed, advances it only for the first fragment, preserves the fragment bits in `seq_ctrl`, and writes the sequence field into the 802.11 header.

## Dependencies

`mac.h` depends on `<net/mac80211.h>` for `ieee80211_hw`, `ieee80211_vif`, `ieee80211_txq`, TX flags, headers, and channel definitions. It includes `core.h` for `struct ath10k`, `struct ath10k_vif`, and driver-private fields. It forward-declares WMI TLV TX pause enums so users do not need the full WMI header through this interface.

## Integration Points

The file is a central contract between bus/HIF code, firmware event handling, and the mac80211-facing implementation. PCI, SNOC, WMI, HTT, and workqueue code can call into MAC helpers for scan completion, TX draining, rfkill, and beacon state without including MAC implementation internals. `ath10k_tx_h_seq_no()` integrates directly with the TX path by consuming mac80211 control flags and mutating the wire header before transmit.

## Risks

The inline sequence-number helper is sensitive to fragmentation flags and endian handling; a wrong update would create duplicate or malformed 802.11 sequence control fields. Many declarations imply cross-file locking contracts, but this header only documents them through names, so callers must know which functions require driver mutexes, spinlocks, or mac80211 context. The forward declarations reduce include coupling but can hide ABI changes in WMI enum definitions until compile time.

## Test/Build Signals

Useful build signals are compile coverage of ath10k MAC users and sparse/endian checks around `seq_ctrl`. Runtime signals include successful mac80211 registration/unregistration, scan completion without stuck work, TX queue progress after pause/unpause, and correct management/beacon behavior. Sequence-number regressions would usually appear as association, fragmentation, replay, or management-frame interoperability failures.
