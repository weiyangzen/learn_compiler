# Research: sources/linux/drivers/net/wireless/ath/ath11k/p2p.c

## Purpose
This file converts firmware P2P Notice of Absence data into a vendor-specific P2P information element and stores it on the matching AP-mode ath11k VIF. It lets firmware NOA/OPPPS state become available to beacon/probe-response generation through `arvif->u.ap.noa_data`.

## Important APIs/Data Structures
The exported functions are `ath11k_p2p_noa_update` and `ath11k_p2p_noa_update_by_vdev_id`. Internal helpers compute IE length, fill the P2P IE and NOA attribute, and replace the stored IE pointer under `ar->data_lock`.

The key inputs are `struct ath11k_wmi_p2p_noa_info`, its NOA descriptor array, and WMI bitfields such as `WMI_P2P_NOA_INFO_CTWIN_TU`, `WMI_P2P_NOA_INFO_OPP_PS`, `WMI_P2P_NOA_INFO_DESC_NUM`, and `WMI_P2P_NOA_INFO_INDEX`.

## Control Flow
`ath11k_p2p_noa_update` takes `data_lock`, clears any old NOA IE, computes the new IE length, allocates atomic memory if needed, fills the vendor IE, and installs it. If there are no NOA descriptors and opportunistic power save is disabled, the stored IE is simply cleared.

`ath11k_p2p_noa_update_by_vdev_id` builds an iterator argument and uses `ieee80211_iterate_active_interfaces_atomic` to find the active interface with the matching vdev ID. The iterator converts the mac80211 VIF to `ath11k_vif` and calls the direct update function.

## Dependencies
The file depends on ath11k core VIF state, WMI P2P NOA structures, mac80211 active-interface iteration, cfg80211 P2P IE constants, endian helpers, bitfield helpers, and `GFP_ATOMIC` allocation because updates run under spinlock/atomic contexts.

## Integration Points
WMI event handling can call `ath11k_p2p_noa_update_by_vdev_id` when firmware reports NOA changes for a vdev. Beacon/probe response construction elsewhere in the MAC layer consumes `arvif->u.ap.noa_data` and `arvif->u.ap.noa_len`.

## Risks
The code trusts the firmware descriptor count to fit the destination allocation derived from the same field; malformed firmware values would make the calculated length critical. Allocation failure silently drops the NOA IE after clearing the old one. The stored pointer is protected by `data_lock`, so all readers must use the same synchronization or equivalent lifetime rules.

## Test/Build Signals
Build requires P2P and WMI types from ath11k/mac80211 headers. Runtime signals include NOA IE appearance/disappearance in AP/P2P GO beacons, correct OPPPS/CTWindow and descriptor encoding, safe updates during active-interface iteration, and no use-after-free reports while beaconing reads the stored IE.
