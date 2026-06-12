# Research: sources/linux/net/mac80211/cfg.c

## Purpose
`cfg.c` is mac80211's cfg80211 operations implementation. It translates nl80211/cfg80211 requests into mac80211 interface, key, station, AP, mesh, scan, channel, power, management TX, NAN, MLO, radar, color-change, and measurement operations, and publishes the `mac80211_config_ops` callback table used when registering the wiphy.

## Important APIs/Data Structures
- `const struct cfg80211_ops mac80211_config_ops` is the main exported callback table for cfg80211.
- Interface helpers include `ieee80211_add_iface()`, `ieee80211_del_iface()`, `ieee80211_change_iface()`, monitor option handling, and MLO link add/delete operations.
- Key helpers include `ieee80211_add_key()`, `ieee80211_lookup_key()`, `ieee80211_del_key()`, `ieee80211_get_key()`, and default key setters.
- AP/beacon helpers include `ieee80211_assign_beacon()`, `ieee80211_start_ap()`, `ieee80211_change_beacon()`, `ieee80211_stop_ap()`, CSA/color-change helpers, FILS discovery, unsolicted probe response, MBSSID/RNR, FTM responder, and S1G short beacon data.
- Station helpers include add/delete/change station, link-station operations, mesh peer parameters, authorization flags, rate-info export, and 4-address mode changes.
- `ieee80211_link_or_deflink()` centralizes link-id to `struct ieee80211_link_data` resolution for non-MLO and MLO-aware operations.

## Control Flow
Most entry points begin by converting cfg80211 objects (`wiphy`, `wireless_dev`, or `net_device`) into `ieee80211_local` and `ieee80211_sub_if_data`, validating interface type, link id, running state, and driver capability, then updating mac80211 state under the wiphy lock. Many operations finish by invoking driver wrappers such as `drv_start_ap()`, `drv_get_key_seq()`, channel-context helpers, or link/vif configuration notifications.

Key installation rejects invalid link/pairwise combinations, disallows WEP/TKIP in FIPS mode, allocates an `ieee80211_key`, attaches pairwise/group/link metadata, validates station association for pairwise keys, marks management-frame RX flags where MFP applies, and links the key into station or link state. Key retrieval locates the key, reports cipher and sequence counters from software PN state or driver `get_key_seq()` for hardware-managed IVs.

AP startup configures link capabilities from HT/VHT/HE/EHT/UHR parameters, MBSSID roles, channel context, control-port behavior, DTIM/beacon parameters, SSID, P2P power-save attributes, beacon rate, beacon/probe/FILS/unsolicited-probe data, optional S1G short beacon, then calls the driver start hook, recalculates DTIM counters, notifies configuration changes, and brings carrier up. Stop AP reverses beacon/probe state, channel use, keys, and carrier state. The final ops table wires these and many other static helpers to cfg80211.

## Dependencies
- cfg80211/nl80211 APIs and structures for every userspace-visible wireless operation.
- mac80211 private state from `ieee80211_i.h`, driver wrappers from `driver-ops.h`, rate helpers, mesh helpers, and WME helpers.
- Kernel networking primitives including rtnetlink, net namespaces, RCU, FIPS state, netdev carrier, and SKBs.
- Many functions are conditionally meaningful depending on driver capabilities, interface type, MLO link presence, and Kconfig options such as mesh, PM, and testmode.

## Integration Points
- Registered with cfg80211 as the operations table for mac80211-backed wiphys.
- Called by nl80211 userspace tools and daemons for interface creation, AP setup, station management, key management, scanning, association, mesh, NAN, radar/CAC, management TX, and MLO operations.
- Calls into lower mac80211 modules for interface lifecycle, channel contexts, MLME, IBSS/OCB/mesh, scan/offchannel, TDLS, key handling, TXQ stats, airtime/FTM stats, and color/CSA work.
- Calls into drivers exclusively through mac80211 driver-operation wrappers so hardware state follows cfg80211 requests.

## Risks
- The file is a large policy boundary; small validation changes can alter userspace ABI behavior.
- Link-id handling must distinguish non-MLO default links, MLO required links, group keys, and pairwise keys correctly.
- Beacon/AP update paths allocate composite RCU objects containing head, tail, MBSSID, and RNR data; size and pointer layout mistakes can corrupt beacon state.
- Driver notification ordering matters for channel assignment, AP start/stop, key upload, CSA/color changes, and carrier transitions.
- FIPS, MFP, EPP peers, control-port encryption, and early key installation paths are security-sensitive.
- Conditional mesh/PM/testmode sections must stay aligned with the ops table and Makefile/Kconfig selection.

## Test/Build Signals
- Build signals include compatibility with cfg80211 ops signatures and all referenced mac80211 helper APIs.
- Basic runtime coverage should create/change/delete interfaces, add/delete/get keys, start/change/stop APs, scan, associate/deauthenticate, and query stations/surveys.
- Security-sensitive tests should cover FIPS rejection of WEP/TKIP, MFP management key handling, pairwise key station validation, and hardware/software PN sequence reporting.
- AP tests should cover MBSSID/RNR beacons, FILS discovery, unsolicited probe response, S1G short beacons, CSA, color change, and MLO link-specific AP operation.
- Feature matrix tests should include mesh-enabled and mesh-disabled builds, PM-enabled builds, NAN, radar/CAC, txq stats, FTM/PMSR, and MLO link-station operations.
