# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/mld-mac.c

## Purpose

This file implements MLD MAC context configuration for the iwlwifi MVM driver. It builds and sends firmware `MAC_CONFIG_CMD` add, modify, and remove operations for station, AP, monitor, P2P device, and IBSS interface types when the MLD firmware API is used.

It is the MLD counterpart to the older MAC context helpers, with per-link HE/EHT capability aggregation and MLD address fields.

## Important APIs and Data Structures

- `iwl_mvm_mld_mac_ctxt_add()`: adds a MAC context to firmware, initializes last non-QoS sequence tracking, and marks `mvmvif->uploaded`.
- `iwl_mvm_mld_mac_ctxt_changed()`: modifies an already uploaded MAC context, optionally forcing station association state off.
- `iwl_mvm_mld_mac_ctxt_remove()`: removes an uploaded MAC context by id/color and clears `mvmvif->uploaded`.
- `iwl_mvm_mld_mac_ctxt_cmd_common()`: fills fields common to all MAC types, including `id_and_color`, action, MAC type, local MLD address, ACK policy, filter defaults, and HE/EHT capability bits discovered from active `vif->link_conf[]`.
- `struct iwl_mac_config_cmd_v3`: firmware MAC configuration command payload. The code handles command versions 2 and 3 through different `wifi_gen` layouts.

## Control Flow

Every add or modify operation enters `iwl_mvm_mld_mac_ctx_send()`, which dispatches by `vif->type`. Each type-specific command builder initializes a zeroed command, calls `iwl_mvm_mld_mac_ctxt_cmd_common()`, then sets type-specific fields before sending through `iwl_mvm_mld_mac_ctxt_send_cmd()`.

For station interfaces, `iwl_mvm_mld_mac_ctxt_cmd_sta()` accepts multicast traffic, handles P2P CTWindow, sets `client.is_assoc` according to `vif->cfg.assoc` and `force_assoc_off`, enables high-priority coexistence before authorization when supported, accepts beacons while unassociated or lacking timing data, sets association id, accepts probe requests for associated P2P clients that registered them, and includes TWT policy when HE is active.

For monitor interfaces, `iwl_mvm_mld_mac_ctxt_cmd_listener()` enables promiscuous reception of control, management, beacons, probe requests, and group frames. For IBSS, `iwl_mvm_mld_mac_ctxt_cmd_ibss()` accepts beacons, probe requests, and group frames. For P2P device interfaces, `iwl_mvm_mld_mac_ctxt_cmd_p2p_device()` sets extended discovery state and accepts management frames. For AP/GO, `iwl_mvm_mld_mac_ctxt_cmd_ap_go()` delegates AP filter-flag selection to `iwl_mvm_mac_ctxt_cmd_ap_set_filter_flags()`.

Removal is simpler: `iwl_mvm_mld_mac_ctxt_remove()` sends a remove action with the MAC id and clears uploaded state only after the firmware command succeeds.

## Dependencies

This file includes `mvm.h` and relies on MVM-local helpers for MAC type selection, ACK policy, P2P CTWindow, TWT policy, AP filter flag generation, last non-QoS sequence state, firmware command lookup, and command submission. It depends on mac80211 VIF configuration, RCU access to `vif->link_conf[]`, module parameters disabling 11ax/11be, and firmware capability/version reporting.

## Integration Points

- Called by MLD mac80211 operations in `mld-mac80211.c` during interface add/remove, association changes, link-info changes, AP start/stop, P2P device updates, and filter changes.
- Shares policy helpers with the non-MLD MAC context code, such as AP filter flag setup, station TWT policy, P2P opportunistic power-save state, and NIC ACK support.
- Firmware integration is through `WIDE_ID(MAC_CONF_GROUP, MAC_CONFIG_CMD)`.
- The uploaded state in `mvmvif->uploaded` guards later modify/remove operations across the MLD interface lifecycle.

## Risks

- `iwl_mvm_mld_mac_ctxt_cmd_common()` returns early for unsupported command versions or disabled 11ax, but callers still send the command object. Build/runtime review should verify the resulting command contents are acceptable in all early-return cases.
- HE/EHT support is aggregated across link configurations. Missing or stale RCU link configuration can cause firmware to receive incomplete capability state.
- EHT is intentionally ignored if HE is absent because the firmware API cannot express EHT without HE. Changes to capability negotiation must preserve that constraint.
- Station association state can be forced off during CSA or teardown. Incorrect `force_assoc_off` use can alter firmware filtering and coexistence policy at the wrong time.
- Uploaded-state warnings protect against duplicate add, modify of inactive MACs, and removal of inactive MACs; callers must maintain strict lifecycle ordering.

## Test and Build Signals

- Build should cover command version 2 and version 3 layouts for `MAC_CONFIG_CMD`.
- Interface lifecycle tests should exercise station, AP/GO, monitor, P2P device, and IBSS add/modify/remove flows.
- Association tests should verify filter flags before association, after association, P2P probe-request registration, high-priority coexistence before authorization, and TWT policy programming.
- Multi-link tests should verify HE/EHT capability detection across multiple `vif->link_conf[]` entries.
- Useful runtime signals are `WARN_ONCE` messages for inactive/duplicate MAC operations and `"Failed to send MAC_CONFIG_CMD"` error logs.
