# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/mld-mac80211.c

## Purpose

This file provides the MLD-specific `ieee80211_ops` implementation for the iwlwifi MVM driver. It connects mac80211 callbacks to MLD-aware MAC context, link context, station, key, channel-context, AP/IBSS, power, filter, and remain-on-channel flows while reusing common helpers from the non-MLD mac80211 layer.

The exported `iwl_mvm_mld_hw_ops` table is the MLD-mode operations table corresponding to `iwl_mvm_hw_ops` in `mac80211.c`.

## Important APIs and Data Structures

- `const struct ieee80211_ops iwl_mvm_mld_hw_ops`: MLD mac80211 operations table. It reuses common TX, AMPDU, start/stop, scan, key, flush, survey, PMSR, timestamping, and channel-context helpers, while replacing interface, link-info, VIF config, station state, AP/IBSS, and ROC callbacks with MLD variants.
- `iwl_mvm_mld_mac_add_interface()` and `iwl_mvm_mld_mac_remove_interface()`: MLD interface lifecycle callbacks.
- `__iwl_mvm_mld_assign_vif_chanctx()` and `__iwl_mvm_mld_unassign_vif_chanctx()`: MLD channel-context attachment and detachment helpers used directly and through channel-context switching.
- `iwl_mvm_send_ap_tx_power_constraint_cmd()`: sends 6 GHz AP TX power constraints for station and AP contexts.
- `iwl_mvm_mld_start_ap_ibss()` and `iwl_mvm_mld_stop_ap_ibss()`: MLD AP/IBSS start and stop flows using per-link multicast/broadcast stations.
- `iwl_mvm_mld_mac_sta_state()`: adapts common station-state logic to MLD station operations.

## Control Flow

Interface add begins by locking `mvm`, initializing `mvmvif`, setting removal flags, preserving beacon statistics across restart, allocating a MAC context id, assigning `vif_id_to_mac`, setting default-link firmware state invalid, and uploading the MLD MAC context. It disables beacon filtering initially, reserves beacon-filter ownership for one non-P2P station interface, points `link[0]` to `deflink`, adds the default link, records P2P device VIFs, updates power, registers traffic classification, handles monitor flags, adds debugfs links, and registers CSME/MEI netdev data when appropriate. Error unwinding removes MAC context and beacon-filter ownership.

Interface removal prepares MAC removal, removes TCM tracking for non-AP/IBSS, clears MEI and beacon-filter ownership, resets FTM stats, removes debugfs, updates power, then either removes a P2P device link or disables normal links. It removes the MLD MAC context, clears `vif_id_to_mac`, frees probe-response data, and clears monitor state.

Channel-context assignment resolves the firmware PHY context from `ctx->drv_priv`, stores it in the per-link `mvmvif->link[link_id]`, updates AP MAC context before link setup, sends a link update first with PHY id, then activates active links with rates info. Station links receive AP TX power constraints. Power is updated before quotas, and monitor mode creates a sniffer station. Failure deactivates the link, clears the PHY context, and updates power.

AP/IBSS start sends 6 GHz AP TX power constraints for AP mode, uploads the beacon template, updates the link context, adds multicast and broadcast internal stations, runs shared AP/IBSS activation, refreshes P2P device MAC state, updates BT coexistence, tears down TDLS if multiple PHY contexts are active, and restarts FTM responder. Stop runs shared AP/IBSS stop, updates P2P device MAC state, clears FTM responder state, removes broadcast/multicast stations, and updates power.

Station state changes use `iwl_mvm_mac_sta_state_common()` with MLD callbacks: add/update/remove from `mld-sta.c` and MAC context modify from `mld-mac.c`. Link-info changes are split by interface type. Station link changes update link context bits for active state, QoS, ERP slot, HE, and EHT; then they update the MAC context, BSSID copy, and shared station BSS handling. AP/IBSS link changes update link protection/QoS/rate/HE state, beacon templates, and FTM responder state.

Remain-on-channel uses `iwl_mvm_roc_common()` with MLD-specific helpers. P2P-device linking updates link context active/rates state and only then adds a broadcast station, preserving firmware ordering.

## Dependencies

This file includes `mvm.h` and depends on MVM link-management helpers (`iwl_mvm_add_link`, `iwl_mvm_remove_link`, `iwl_mvm_disable_link`, `iwl_mvm_link_changed`), MLD MAC context helpers, MLD station helpers, common mac80211 helpers from `mac80211.c`, firmware command version lookups, power/quota/time-event code, FTM, BT coexistence, TDLS, MEI integration, and mac80211 MLO structures such as per-link `struct ieee80211_bss_conf`.

## Integration Points

- `iwl_mvm_mld_hw_ops` is selected by higher-level driver setup when the MLD firmware API is used.
- MAC context operations are delegated to `mld-mac.c`.
- Station operations are delegated to `mld-sta.c`.
- Key operations still enter the shared `.set_key = iwl_mvm_mac_set_key`, which then selects `mld-key.c` when `SEC_KEY_CMD` is available.
- Shared common code in `mac80211.c` supplies TX, AMPDU, start/stop, scan, station-state common logic, AP/IBSS common handling, channel-context switch common logic, ROC common logic, flush, statistics, FTM/PMSR, RX sync, and timestamping.
- Firmware integration uses MAC_CONF, PHY_OPS, DATA_PATH, and link-context command families.

## Risks

- MLD flows are heavily per-link. Any mismatch among `link_conf->link_id`, `mvmvif->link[]`, `fw_link_id`, `phy_ctxt`, and mac80211 active-link state can break link activation, key placement, station mapping, or TX power constraints.
- Power updates must precede quota updates in several paths. Reordering can trigger firmware complaints.
- P2P device and monitor flows have specialized link/station setup and teardown. Missing cleanup can leave internal stations or PHY references.
- AP CSA unassignment blocks all stations and stores `csa_tx_blocked_vif`; the follow-up beacon timeout/unblock logic depends on shared code.
- The source text includes visible duplicated tokens in this snapshot, including a duplicated `old_state` parameter in `iwl_mvm_mld_mac_sta_state()` and a duplicated `NL80211_IFTYPE_MONITOR` case. The former is a likely compile blocker unless corrected elsewhere before build.

## Test and Build Signals

- Build should compile this file with MLD API enabled and catch duplicated function parameters or switch cases in the local snapshot.
- Interface tests should cover station, AP, IBSS, P2P device, and monitor add/remove under normal start and hardware restart.
- Link tests should cover chanctx assign/unassign/switch, active and inactive MLO links, 6 GHz TPE updates, AP link activation, station association, and link-info changes for QoS/ERP/HE/EHT/TX power.
- AP/IBSS tests should validate multicast and broadcast internal station ordering and cleanup.
- ROC tests should verify station HS20/AUX ROC and P2P device ROC with both aux and non-aux paths.
- Runtime signals include failed link updates, MAC context update errors, AP TX power command failures, station state warnings, and monitor sniffer station add/remove failures.
