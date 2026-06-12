# Research: sources/linux/drivers/net/wireless/ath/ath11k/peer.h

## Purpose
This header defines the ath11k peer object and declares the peer-management API used by MAC, WMI event handling, datapath, and teardown paths.

## Important APIs/Data Structures
`struct ath11k_peer` contains list linkage, mac80211 station pointer, vdev ID, MAC address, firmware peer ID, AST hash, pdev index, hardware peer ID, key pointers indexed by WMI key index, RX TID state, rhashtable nodes for ID and address lookup, multicast/unicast key indexes, pairwise/group security types, authorization state, and datapath setup state.

The API includes map/unmap event handlers, lookup helpers by vdev/address, address, peer ID, or vdev ID, peer create/delete/cleanup, peer-delete wait, rhashtable init/destroy, and rhashtable deletion.

## Control Flow
The header exposes the object layout used by `peer.c`. Event handlers populate and remove peers as firmware reports mapping changes; create/delete functions drive WMI commands and wait for those events; lookup helpers support datapath and MAC consumers.

## Dependencies
The structure depends on Linux list/rhashtable primitives, mac80211 station/key types, WMI key limits, datapath RX TID state, Ethernet address length, and ath11k security constants from the included driver headers.

## Integration Points
MAC station lifecycle code creates and deletes peers through this API. WMI/HTT event handling reports peer map/unmap. Datapath code looks up peers for RX/TX processing and security validation. Key installation updates the peer key/security fields declared here.

## Risks
Fields have different locking domains: key pointers are explicitly protected by `ab->data_lock`, while list and rhashtable membership are protected by `base_lock` and `tbl_mtx_lock` in the implementation. Consumers must not assume a peer found in one index is still valid after dropping the relevant lock.

## Test/Build Signals
Compile coverage should include peer users in MAC, WMI, and datapath code. Runtime signals include successful peer creation/deletion, lookup by all supported keys, key index updates, RX TID setup/teardown, and no peer leaks or stale rhashtable entries after vdev cleanup.
