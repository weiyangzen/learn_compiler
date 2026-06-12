# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/rxon.c

## Purpose

This file manages DVM RXON configuration, which is the firmware-side receive and association state for BSS/PAN contexts. It initializes RXON staging state, validates and commits channel/BSSID/filter/rate/HT settings, sends RXON/RXON_ASSOC/RXON_TIMING/QoS/PAN/tx-power commands, and handles mac80211 configuration and BSS-change callbacks.

## Important APIs and Data Structures

- `iwl_connection_init_rx_config()`: initializes a context's staging RXON fields from interface type, current channel, band, addresses, and default HT basic rates.
- `iwlagn_commit_rxon()`: central commit path from staging RXON to firmware active RXON.
- `iwlagn_mac_config()`: mac80211 config callback for channel, power-save, idle, SMPS, and TX power changes.
- `iwlagn_bss_info_changed()`: mac80211 BSS-change callback for association, QoS, beacon, protection, HT, BSSID, AP/IBSS beaconing, and calibration triggers.
- `iwlagn_post_scan()`: applies deferred power, TX power, RXON, and PAN updates after scan completion.
- `iwl_set_rxon_channel()`, `iwl_set_flags_for_band()`, `iwl_set_rxon_ht()`, and `iwlagn_config_ht40()`: helpers for staging channel/band/HT flags.
- `iwlagn_set_pan_params()`: programs time slots for BSS/PAN coexistence.
- `iwl_send_rxon_timing()`, `iwlagn_rxon_connect()`, and `iwlagn_rxon_disconn()`: connection/disconnection command sequencing helpers.

State is organized around `struct iwl_rxon_context`, especially `staging`, `active`, `timing`, `qos_data`, HT fields, context IDs, VIF pointers, station IDs, and context-specific command IDs.

## Control Flow

Initial context setup calls `iwl_connection_init_rx_config()`, which clears staging, sets `dev_type` and filter defaults by interface type, copies the VIF MAC address when present, programs the current channel and band flags, and initializes HT basic rates.

Most firmware updates flow through `iwlagn_commit_rxon()`. It requires `priv->mutex`, checks device liveness and active context state, forces TSF-to-host, recalculates ACK/basic rates, applies self-CTS and short-slot policy, validates staging with `iwl_check_rxon_cmd()`, and aborts incompatible channel switches. If `iwl_full_rxon_required()` says only mutable fields changed, it sends `RXON_ASSOC`, updates active state, applies deferred TX power, and refreshes power mode. Otherwise it configures hardware crypto, sends a disassociated RXON first through `iwlagn_rxon_disconn()`, updates PAN parameters, and if association is requested calls `iwlagn_rxon_connect()`.

The full disconnect path clears firmware association, handles PAN deactivation waits when needed, restores driver-known station state after unassociated RXON clears firmware station/key tables, updates the broadcast station, and restores default WEP keys. The connect path sends timing before associated RXON for BSS, updates QoS, sends AP/IBSS beacons when required, sends full RXON, initializes sensitivity, and sends TX power after tune.

`iwlagn_mac_config()` reacts to channel/SMPS changes by recalculating chains and HT40 state for every context, updating channel and band flags, and refreshing broadcast stations. It handles power-save/idle through `iwl_power_update_mode()`, TX power through `iwl_set_tx_power()`, and commits contexts whose staging differs from active.

`iwlagn_bss_info_changed()` updates association flags, AID, QoS, preamble/protection flags, HT protection and chain needs, BSSID, beaconing state, pre-association beacon awareness, and commits forced or changed RXON state. On association it enables power management if chain-noise calibration is already done, resets chain-noise calibration otherwise, and starts runtime calibration. It also manages IBSS station add/remove and beacon updates.

## Dependencies

This file depends on mac80211 configuration and BSS-change structures, firmware command helpers, transport definitions, module parameters for software crypto, calibration commands, power management helpers, station/key restoration from `sta.c`, scan status from `scan.c`, and Bluetooth coexistence/RSSI monitoring hooks. It also uses RXON flag definitions, PAN command layouts, and hardware/NVM TX power constraints from DVM headers.

## Integration Points

- mac80211 invokes `iwlagn_mac_config()` and `iwlagn_bss_info_changed()`.
- `scan.c` calls `iwlagn_post_scan()` after scan completion.
- `sta.c` is tightly coupled for station clearing/restoration, broadcast station updates, and default WEP key restoration after RXON transitions.
- Firmware receives RXON, RXON_ASSOC, RXON_TIMING, QoS, WIPAN, TX power, beacon, and calibration commands.
- Power and thermal code interact through `iwl_power_update_mode()`, `iwl_power_set_mode()`, and TX power commands.
- Channel-switch handling interacts through `STATUS_CHANNEL_SWITCH_PENDING` and `iwl_chswitch_done()`.

## Risks

- RXON commit sequencing is fragile: station restoration and WEP restoration are required because unassociated RXON clears firmware state.
- The distinction between full RXON and RXON_ASSOC must match firmware mutability rules. Sending RXON_ASSOC for a full-tune change would leave firmware state inconsistent.
- PAN slot calculation assumes two contexts and matching beacon intervals for certain AP/PAN combinations.
- TX power changes are deferred during scans or uncommitted RXON changes; missing post-scan handling can leave stale power settings.
- HT40 flags depend on channel definition, peer capabilities, protection mode, and context state. Incorrect extension-channel handling can misconfigure firmware.
- BSS-change handling modifies many staging fields before one commit; unrelated changes can interact through a single RXON transition.

## Test and Build Signals

Build signals include valid mac80211 callback signatures, RXON command structure layouts, and conditional debug output. Runtime signals include clean association/disassociation, successful `RXON`, `RXON_ASSOC`, `RXON_TIMING`, QoS, WIPAN, and TX power commands, no invalid RXON warnings, restored stations/keys after disconnect RXON, correct AP/IBSS beacon programming, and successful deferred commit after scans. Edge tests should cover 2.4/5 GHz channel switches, HT20/HT40 changes, AP, station, IBSS, monitor, PAN coexistence, RF-kill, software crypto, and scan-during-config changes.
