# Research: sources/linux/drivers/net/wireless/ath/ath12k/mac.h

## Purpose

This header is the ath12k MAC-layer contract with mac80211/cfg80211 and adjacent driver subsystems. It centralizes constants, capability helpers, regulatory transmit-power structures, and the exported prototypes implemented mostly by `mac.c` and consumed by peer, regulatory, P2P, data-path, and bus code.

## Important APIs/Data Structures

- `struct ath12k_generic_iter` and `struct ath12k_mac_get_any_chanctx_conf_arg` are small iterator payloads for mac80211 interface/channel-context walks.
- `enum ath12k_supported_bw`, `enum ath12k_gi`, and `enum ath12k_ltf` encode ath12k bandwidth, guard interval, and LTF values before conversion to mac80211/nl80211 representations.
- `struct ath12k_chan_power_info` and `struct ath12k_reg_tpc_power_info` carry 6 GHz regulatory/TPE transmit-power data used when programming firmware.
- HE capability macros such as `HECAP_PHY_SUBFMR_GET()` extract beamforming and UL MU capability bits from mac80211 HE PHY capability arrays.
- The prototypes expose MAC lifecycle (`ath12k_mac_allocate/register/unregister/destroy`), scan completion and 11d scan helpers, vdev and vif lookup, peer cleanup, rfkill, keying, station state, channel context, ROC, MLO setup, firmware stats, management transmit, and P2P NOA IE insertion.

## Control Flow

`mac.h` does not implement behavior, but it defines the cross-file flow shape. Bus/core code allocates and registers MAC state through `ath12k_mac_allocate()` and `ath12k_mac_register()`. mac80211 then enters the `ath12k_mac_op_*` callbacks for start/stop, interface lifecycle, scanning, keys, station state, channel contexts, tx queues, antenna settings, AMPDU, survey, statistics, remain-on-channel, MLO link activation, and tx power.

Runtime event paths call back into helpers declared here: WMI/regulatory code uses `ath12k_mac_update_freq_range()` and `ath12k_mac_fill_reg_tpc_info()`, peer cleanup uses `ath12k_mac_peer_cleanup_all()`/`ath12k_mac_dp_peer_cleanup()`, and P2P beacon/probe handling uses `ath12k_mac_add_p2p_noa_ie()`.

## Dependencies

- Linux wireless APIs from `<net/mac80211.h>` and `<net/cfg80211.h>`.
- ath12k WMI definitions via `wmi.h`, including regulatory AP power types and station keepalive methods.
- Driver-private types forward-declared here but defined elsewhere, including `struct ath12k`, `struct ath12k_base`, `struct ath12k_hw`, `struct ath12k_hw_group`, link vif/station types, HAL encryption types, and firmware stats request types.

## Integration Points

- mac80211 integration is the main surface: the `ath12k_mac_op_*` prototypes map directly to `ieee80211_ops` behavior.
- Regulatory integration appears through TPC structures, bandwidth conversions, and `ath12k_mac_update_freq_range()`.
- MLO integration appears in default/invalid link IDs, scan-link masks, maximum active links, `ath12k_mac_mlo_*()`, `ath12k_mac_op_change_sta_links()`, `ath12k_mac_op_can_activate_links()`, and multicast address update helpers.
- Data path and security integration appear through peer cleanup, transmit drain/wait helpers, encryption-type conversion, and management TX handling.

## Risks

- This header is broad and highly shared; prototype or structure changes ripple through mac80211 callbacks, WMI event handling, peer management, and regulatory code.
- Link ID constants must stay aligned with mac80211 MLO limits. Misusing `ATH12K_FIRST_SCAN_LINK`, `ATH12K_SCAN_LINKS_MASK`, or `ATH12K_INVALID_LINK_ID` can misroute link-specific state.
- Regulatory power arrays assume ath12k only handles 320 MHz as 16 subchannels; widening the model requires coordinated firmware and mac80211 changes.
- Keepalive constants intentionally avoid firmware keepalive behavior in favor of hostapd. Treating them as ordinary timeout values would change AP behavior.

## Test/Build Signals

- Build signal: this header must compile with all users of the declared MAC callbacks and shared structs.
- Runtime signal: successful mac80211 registration, interface creation/removal, scan completion, key installation, station transitions, channel context operations, and MLO link activation validate the exported callback contracts.
- Regulatory signal: 6 GHz TPC updates and channel-list refreshes exercise the power and bandwidth conversion types declared here.
