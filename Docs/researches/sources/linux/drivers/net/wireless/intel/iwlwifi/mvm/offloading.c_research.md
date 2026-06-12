# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/offloading.c

## Purpose
This file builds firmware protocol-offload commands used around WoWLAN and low-power operation. It programs ARP, IPv6 neighbor solicitation, and BTM offload state, and stores QoS sequence counters for wakeup transmission continuity.

## Important APIs/Data Structures
The public functions are `iwl_mvm_set_wowlan_qos_seq` and `iwl_mvm_send_proto_offload`. `iwl_mvm_set_wowlan_qos_seq` fills `struct iwl_wowlan_config_cmd_v6` QoS sequence values from `struct iwl_mvm_sta` TID state. `iwl_mvm_send_proto_offload` selects among `struct iwl_proto_offload_cmd_v1`, `v2`, `v3_small`, and `v4` command layouts, then sends `PROT_OFFLOAD_CONFIG_CMD`.

Important inputs are `struct iwl_mvm_vif` IPv6 target addresses, tentative address bitmap, `vif->cfg.arp_addr_list`, firmware capability flags such as new NS offload small/large and six-address support, firmware command version, offload enable flags, command flags, and station ID.

## Control Flow
QoS sequence setup iterates over all TIDs, subtracts `0x10` from the next sequence value kept by the driver, and writes little-endian values for firmware, because firmware increments before use while the driver stores the next value after use.

Protocol offload starts with a zeroed command union and asks firmware for the command version. When IPv6 support is compiled in, the function chooses the neighbor-solicitation layout from firmware capability flags. New NS offload formats build target-address entries and deduplicate solicited-node multicast destinations into `ns_config` entries. Older formats copy target IPv6 addresses into fixed arrays. Tentative IPv6 addresses are skipped only when NS offload is enabled, avoiding invalid offload behavior during duplicate-address detection.

The common portion is then selected, ARP offload is enabled if an IPv4 ARP address exists, BTM offload is enabled if supported, and `common->enabled` is filled unless offloading is explicitly disabled. Version 4 and later include `sta_id`. The final command size and pointer are adjusted for the selected layout before `iwl_mvm_send_cmd`.

## Dependencies
The file depends on IPv6 address helpers, Linux bit operations, mac80211 vif configuration, firmware protocol-offload API definitions from `mvm.h`, firmware capability/version helpers, and `iwl_mvm_send_cmd`.

## Integration Points
Power-management and suspend paths call this command to keep ARP/NS/BTM handling in firmware while the host sleeps. `mvm.h` declares both public functions. Per-vif IPv6 state is populated by IPv6 address-change handling elsewhere and consumed here. WoWLAN configuration uses the QoS sequence helper to keep AP station counters aligned.

## Risks
Command layout selection depends on both capability flags and command version; using the wrong size or pointer can corrupt the firmware command. New NS offload uses separate limits for target addresses and NS config entries, so indexing and skipped tentative addresses must stay consistent with the valid-address count. IPv6 tentative handling has protocol impact: offloading a tentative address could violate RFC4862, while skipping it when offload is disabled would suppress wakeups. Only the first ARP address is programmed.

## Test/Build Signals
Build coverage should include configurations with and without `CONFIG_IPV6`. Runtime tests should cover no addresses, ARP-only, IPv6-only, ARP plus IPv6, tentative IPv6 addresses with `offload_ns` true and false, each firmware NS offload capability layout, command version below and above 4, disable-offloading mode, and BTM-capable firmware.
