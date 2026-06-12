# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/ap.c

## Purpose
This file implements AP/IBSS beacon template preparation, AP startup/teardown sequencing, and storage of AP keys that arrive before firmware broadcast/multicast stations are ready.

## Important APIs/data structures
Public APIs include `iwl_mld_set_tim_idx()`, `iwl_mld_get_rate_flags()`, `iwl_mld_send_beacon_template_cmd()`, `iwl_mld_update_beacon_template()`, `iwl_mld_store_ap_early_key()`, `iwl_mld_free_ap_early_key()`, `iwl_mld_start_ap_ibss()`, and `iwl_mld_stop_ap_ibss()`. It fills firmware `struct iwl_mac_beacon_cmd` and uses per-link `ap_early_keys`.

## Control flow
Beacon update obtains a mac80211 beacon template, fills link ID, TIM/BTWT/CSA/ECSA offsets, byte count, rate flags, and FILS short SSID when applicable, then sends `BEACON_TEMPLATE_CMD`. AP/IBSS start sends AP power constraint, updates the beacon template, modifies link context, adds multicast and broadcast stations, flushes early keys to firmware, enables P2P/low-latency adjustments, and updates PHY channel definition. Error paths unwind broadcast/multicast station additions and P2P active state. Stop clears active state, updates P2P and low-latency state, and removes broadcast/multicast stations.

## Dependencies
The file depends on mac80211 beacon APIs, cfg80211 channel definitions, CRC32 for short SSID, firmware TX/beacon command definitions, MLD link/vif helpers, key management, station management, power constraints, PHY updates, and utility IE scanning.

## Integration points
mac80211 AP/IBSS start and stop paths call this file. Debugfs beacon injection reuses rate/TIM/beacon command helpers. Key setup paths can store early AP keys here until AP start can send them to firmware.

## Risks
Beacon parsing must find TIM and offsets in variable-length IEs; malformed templates can produce warnings or wrong firmware offsets. The early-key array can fill and return `-ENOSPC`. Error unwind order must match station creation order. Debugfs beacon injection can block regular template updates while active.

## Test/build signals
Signals include successful AP/IBSS start, valid `BEACON_TEMPLATE_CMD` submission, correct TIM and CSA/ECSA offsets, early keys installed after bcast/mcast stations, clean AP stop, and no failures when P2P device context is modified.
