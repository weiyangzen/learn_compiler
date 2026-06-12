# Research: sources/linux/drivers/net/wireless/realtek/rtw88/bf.c

## Purpose

`bf.c` implements generic `rtw88` beamforming support. It detects whether the current 5 GHz association can use SU or MU beamformee mode, tracks beamformer counts and SU register slot allocation, programs sounding and CSI report registers, writes MU-MIMO GID/user position tables, initializes beamforming PHY defaults, and adjusts CSI report rates.

The file exports several helpers so chip-specific code can reuse common register programming while still controlling when `config_bfee`, `set_gid_table`, or CSI rate operations are invoked.

## Important APIs and Data Structures

- `rtw_bf_assoc` and `rtw_bf_disassoc` are the association lifecycle entry points.
- `rtw_bf_enable_bfee_su` and `rtw_bf_enable_bfee_mu` program SU/MU beamformee hardware state.
- `rtw_bf_remove_bfee_su` and `rtw_bf_remove_bfee_mu` clear beamformee hardware state.
- `rtw_bf_init_bfer_entry_mu`, `rtw_bf_cfg_sounding`, `rtw_bf_cfg_mu_bfee`, `rtw_bf_del_bfer_entry_mu`, and `rtw_bf_del_sounding` are lower-level register helpers.
- `rtw_bf_set_gid_table` copies mac80211 MU group membership and position data into `struct cfg_mumimo_para`.
- `rtw_bf_phy_init` initializes MU TX control, MU ACK policy, NDPA parameter use, NDPA rate, and default CSI rate.
- `rtw_bf_cfg_csi_rate` chooses between 54 Mbps and 24 Mbps CSI rates based on RSSI and updates RRSR/BBPSF control registers.
- Key state lives in `rtwdev->bf_info` and `rtwvif->bfee`: role, MAC address, AID, partial AID, sounding dimensions, SU register index, and SU/MU beamformer counts.

## Control Flow

Association flow:

1. `rtw_bf_assoc` returns immediately on chips without 5 GHz support.
2. It uses RCU and `ieee80211_find_sta` to locate the associated station by BSSID.
3. It compares local 5 GHz VHT capabilities with peer VHT capabilities.
4. MU beamformee mode is preferred when the local device is MU beamformee capable and the peer is MU beamformer capable.
5. If MU limits allow, it fills `bfee` MAC/AID/partial-AID fields, increments `bfer_mu_cnt`, and calls `rtw_chip_config_bfee(..., true)`.
6. Otherwise, if SU capabilities match and SU limits allow, it records sounding dimensions, allocates a free SU register index from `bfer_su_reg_maping`, increments `bfer_su_cnt`, and calls `rtw_chip_config_bfee(..., true)`.

Disassociation flow:

1. `rtw_bf_disassoc` ignores vifs with `RTW_BFEE_NONE`.
2. It decrements the matching SU or MU beamformer count.
3. It calls `rtw_chip_config_bfee(..., false)` so chip-specific code removes hardware state.
4. It resets the vif role to `RTW_BFEE_NONE`.

Hardware programming flow:

1. SU enable selects associated beamformer slot 0 or 1 from `su_reg_index`, writes MAC address and CSI parameters, enables sounding protocol, and sets NDP RX standby time.
2. MU enable builds `mu_bfer_init_para`, writes associated beamformer info, sets CSI report parameters, enables sounding, and enables RX filter bits for action-no-ack, NDPA, and BF report poll frames.
3. MU GID updates write two GID-valid tables and four user-position words through `rtw_bf_cfg_mu_bfee`.
4. Remove helpers clear the associated beamformer registers, CSI parameters, MU TX control, and sounding state when no beamformers remain.

## Dependencies

- Includes `main.h`, `reg.h`, `bf.h`, and `debug.h`.
- Uses mac80211 types and helpers: `struct ieee80211_vif`, `struct ieee80211_bss_conf`, `struct ieee80211_sta`, `ieee80211_find_sta`, RCU locking, VHT capability bits, and MU group fields.
- Uses `rtw_read*`, `rtw_write*`, and masked/set/clear register helpers from the `rtw88` core.
- Depends on chip metadata: `rtwdev->chip->band`, `id`, `bfer_mu_max_num`, `bfer_su_max_num`, and optional chip ops reached through `bf.h`.
- Uses descriptor rate constants such as `DESC_RATE6M`, `DESC_RATE24M`, and `DESC_RATE54M`.

## Integration Points

- Built into `rtw88_core.o` by the Makefile.
- Association/disassociation and BSS info change paths integrate through `rtw_bf_assoc`, `rtw_bf_disassoc`, and `rtw_bf_set_gid_table`.
- Chip-specific implementations integrate through `config_bfee`, `set_gid_table`, and `cfg_csi_rate` ops.
- Debug output uses `RTW_DBG_BF`.
- Exported symbols allow other `rtw88` modules to call the common helper routines.

## Risks

- `rtw_bf_assoc` reads `sta->deflink.vht_cap` after releasing the RCU read lock. This follows the local pattern, but any future changes around station lifetime should preserve safety.
- Beamformer count decrement in `rtw_bf_disassoc` assumes counts are balanced with prior association setup.
- SU register allocation assumes a free bit exists when count limits permit; if mapping state becomes inconsistent, `su_reg_index` may not be assigned as expected.
- CSI rate low-RSSI branch writes the 54 Mbps value into the CSI rate field while returning `DESC_RATE24M`; this may be intentional hardware behavior but is a point to verify when debugging CSI-rate issues.
- Hardware behavior differs for 8822C in CSI bandwidth/rate forcing, so chip checks must stay synchronized with chip capabilities.
- Register writes are direct side effects with no readback validation.

## Test and Build Signals

- Compile `rtw88_core.o` with beamforming enabled through the normal core object list.
- Runtime signals include no warning from failed station lookup during association, expected `RTW_DBG_BF` logs for SU/MU enable and removal, and successful VHT operation with beamforming-capable APs.
- MU-specific tests should cover group membership updates, GID table programming, and disassociation cleanup.
- CSI rate behavior should be tested at RSSI values below and above 40 to verify RRSR and BBPSF programming.

