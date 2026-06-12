# Research: sources/linux/drivers/net/wireless/ath/ath11k/p2p.h

## Purpose
This header exposes ath11k P2P Notice of Absence update helpers and the small iterator argument structure used to map a firmware vdev ID to an active mac80211 interface.

## Important APIs/Data Structures
`struct ath11k_p2p_noa_arg` carries `vdev_id` and a pointer to `struct ath11k_wmi_p2p_noa_info`. The exported functions are `ath11k_p2p_noa_update`, for a known `ath11k_vif`, and `ath11k_p2p_noa_update_by_vdev_id`, for firmware-event paths that only know an `ath11k` radio and vdev ID.

## Control Flow
There is no executable logic in the header. It defines the two update entry points that callers use either directly after resolving a VIF or indirectly via mac80211 interface iteration.

## Dependencies
It includes `wmi.h` and forward-declares `struct ath11k_wmi_p2p_noa_info`. Function prototypes also rely on `struct ath11k` and `struct ath11k_vif` definitions from the wider ath11k core headers included by users.

## Integration Points
WMI P2P/NOA event handling includes this header to update stored NOA IEs. MAC beaconing code can rely on the AP VIF fields populated by the implementation.

## Risks
The header intentionally exposes raw pointers to firmware NOA data; callers must ensure the pointed data remains valid through the update call. The vdev-ID helper can only update active interfaces visible to mac80211 iteration.

## Test/Build Signals
Compile coverage should catch missing ath11k VIF/type declarations in users. Runtime validation belongs to `p2p.c`: WMI NOA events should update the correct active vdev and clear the IE when NOA/OPPPS are disabled.
