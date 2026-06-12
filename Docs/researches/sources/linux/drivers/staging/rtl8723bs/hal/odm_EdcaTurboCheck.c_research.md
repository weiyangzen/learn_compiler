# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_EdcaTurboCheck.c

## Purpose
`odm_EdcaTurboCheck.c` implements ODM EDCA turbo tuning for RTL8723BS by adjusting the best-effort EDCA parameter based on traffic direction, wireless mode, AP vendor, and Wi-Fi spec policy.

## Important APIs/Data Structures
- Static EDCA tables: `edca_setting_DL_GMode[]`, `edca_setting_UL[]`, and `edca_setting_DL[]`, indexed by `HT_IOT_PEER_*`.
- `ODM_EdcaTurboInit()` seeds `DM_EDCA_Table` and clears `recvpriv.bIsAnyNonBEPkts`.
- `odm_EdcaTurboCheck()` checks `ODM_MAC_EDCA_TURBO` and delegates to CE logic.
- `odm_EdcaTurboCheckCE()` computes traffic direction and writes `REG_EDCA_BE_PARAM`.

## Control Flow
Initialization clears the turbo state. Each watchdog pass returns early when not linked, Wi-Fi spec mode is enabled, or the associated AP vendor index is invalid. If there are no non-BE packets, it compares current TX/RX byte counters, selects uplink or downlink bias, applies AP-vendor-specific EDCA overrides, writes the selected BE EDCA parameter, and marks turbo active. If non-BE packets are present and turbo was active, it restores `hal_com_data.AcParam_BE`.

## Dependencies
The file depends on `odm_precomp.h`, `dm_odm_t`, `adapter_to_dvobj()`, `recv_priv`, `registry_priv`, MLME extension state, `HT_IOT_PEER_*` constants, `REG_EDCA_BE_PARAM`, and `rtw_write32()`.

## Integration Points
`ODM_DMInit()` initializes EDCA state and `ODM_DMWatchdog()` calls `odm_EdcaTurboCheck()` when not in power saving. The receive path must maintain `recvpriv.bIsAnyNonBEPkts`; traffic stats come from `dvobj_priv.traffic_stat`.

## Risks
The local variables `bbtchange` and `biasonrx` are hard-coded false, so only one branch of the historic policy is active. EDCA writes are vendor-table driven and can hurt interoperability if AP vendor detection is wrong. Restoring original EDCA depends on `AcParam_BE` being valid.

## Test/Build Signals
Build requires AP vendor constants and EDCA register definitions. Runtime validation should cover linked/unlinked states, Wi-Fi spec disabled/enabled behavior, downlink/uplink traffic skew, non-BE packet restoration, and AP-vendor-specific EDCA parameter selection.
