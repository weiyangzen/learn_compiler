# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/power.c

## Purpose
This file builds and sends device-level and MAC-level power-management commands for MVM. It controls power-save enablement, U-APSD, snooze, keep-alive timing, DTIM skipping, low-power RX, beacon filtering, beacon abort, debugfs power overrides, and firmware notification handling for U-APSD-misbehaving APs.

## Important APIs/Data Structures
Public entry points are `iwl_mvm_power_update_device`, `iwl_mvm_power_vif_assoc`, `iwl_mvm_power_uapsd_misbehaving_ap_notif`, `iwl_mvm_power_mac_dbgfs_read`, `iwl_mvm_enable_beacon_filter`, `iwl_mvm_disable_beacon_filter`, `iwl_mvm_power_update_ps`, and `iwl_mvm_power_update_mac`.

Important internal helpers include `iwl_mvm_power_build_cmd`, `iwl_mvm_power_send_cmd`, `iwl_mvm_power_configure_uapsd`, `iwl_mvm_power_allow_uapsd`, `iwl_mvm_power_config_skip_dtim`, `iwl_mvm_power_set_pm`, `iwl_mvm_power_set_ps`, and `iwl_mvm_power_set_ba`. Main command structures are `struct iwl_device_power_cmd`, `struct iwl_mac_power_cmd`, and `struct iwl_beacon_filter_cmd`. Iterator state is captured in `struct iwl_power_vifs` and `struct iwl_allow_uapsd_iface_iterator_data`.

## Control Flow
Device power update starts from the module power scheme and `mvm->ps_disabled`, then sends `POWER_TABLE_CMD` with device power-save, 32 KHz clock validity, optional D3 no-sleep, and debugfs power-off overrides.

MAC power update collects active vifs, computes which client interfaces may use power management, updates global PS-disabled state, and sends a MAC power table for BSS and P2P client vifs. `iwl_mvm_power_build_cmd` always sets keep-alive, then conditionally enables power-save, power management, SMPS, low-power RX, DTIM skipping, data timeouts, U-APSD, snooze, and debugfs overrides. U-APSD is denied for known misbehaving APs, P2P opportunistic PS limitations, unsupported P2P SCM U-APSD, AP/IBSS coexistence, or conflicting associated station channels.

Beacon filtering is enabled only for the allowed non-P2P station vif with a valid DTIM period. Enabling applies defaults, CQM RSSI parameters, beacon-abort state, and debugfs overrides before sending `REPLY_BEACON_FILTERING_CMD`. Power-save changes update beacon abort when beacon filtering is already active.

The misbehaving-AP notification path receives a firmware station ID, iterates active links, records the AP address on matching vifs, and later blocks U-APSD for that AP. Association clears the stored address when connecting to a different AP.

## Dependencies
The file depends on mac80211 active-interface iteration, vif BSS configuration, MVM low-latency and TDLS helpers, firmware power API constants, firmware command version/capability checks, module parameters, debugfs state in `struct iwl_mvm_vif`, cfg80211 radar channel flags, and endian conversion helpers.

## Integration Points
mac80211 association, BSS info, power-save, and interface state changes call the power update functions declared in `mvm.h`. `ops.c` receives the U-APSD misbehaving AP notification via the RX handler table. Beacon filter state interacts with station mode, CQM RSSI settings, low-latency state, D3/WoWLAN, and `mvm->bf_allowed_vif`.

## Risks
Power policy is highly conditional. Wrong active-vif classification can enable power-save in unsupported coexistence cases or disable it unnecessarily. U-APSD misbehaving AP state is stored by address and station ID matching, so MLO/link assumptions matter. Debugfs overrides can force command fields into combinations not normally produced. DTIM skipping must avoid radar channels and large DTIM periods. Beacon filter enablement silently returns success when not applicable, which can hide unexpected policy decisions.

## Test/Build Signals
Build signals include configurations with and without debugfs and PM sleep. Runtime tests should cover CAM/BPS/LP schemes, global PS-disabled transitions, BSS-only, P2P-only, BSS plus P2P same-channel and different-channel cases, AP coexistence, TDLS-present disablement, D3 timeout values, U-APSD AC selection and QNDP TID, misbehaving AP notification, beacon filter enable/disable, beacon abort updates, and debugfs power readback.
