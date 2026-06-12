# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/rs.h

## Purpose

This header defines rate-scaling and TLC firmware API contracts for iwlwifi. It describes TLC configuration commands, TLC update/debug notifications, legacy and MCS rate indexes, PLCP values, and packed `rate_n_flags` bit layouts for legacy/HT/VHT/HE/EHT/UHR rates.

## Important APIs/Data Structures

- TLC capability enums include `iwl_tlc_mng_cfg_flags`, `iwl_tlc_mng_cfg_cw`, `iwl_tlc_mng_cfg_chains`, `iwl_tlc_mng_cfg_mode`, `iwl_tlc_mng_ht_rates`, `IWL_TLC_MNG_NSS`, and `IWL_TLC_MCS_PER_BW`.
- TLC command layouts are versioned as `iwl_tlc_config_cmd_v3`, `iwl_tlc_config_cmd_v4`, `iwl_tlc_config_cmd_v5`, and current `iwl_tlc_config_cmd`.
- Firmware feedback/debug uses `iwl_tlc_update_notif`, `enum iwl_tlc_update_flags`, `enum iwl_tlc_debug_types`, and `iwl_dhc_tlc_cmd`.
- Rate display/index helpers include `iwl_rate_mcs_info`, legacy/HT/VHT/HE index enums, `IWL_RATE_BIT_MSK()`, and PLCP constants.
- `RATE_MCS_*`, `RATE_HT_*`, `RATE_VHT_*`, `RATE_LEGACY_*`, `RATE_HE_*`, `RATE_MCS_CHAN_WIDTH_*`, and `LQ_*` macros define packed rate fields, antenna masks, GI/LTF, modulation type, channel width, LDPC/STBC/BF, RTS/CTS, and link-quality retry table behavior.
- `struct iwl_lq_cmd` at the end of the file carries link-quality retry settings.

## Control Flow

For rate control, the driver sends a TLC config command describing the station or station mask, PHY ID, max width, modulation mode, chain mask, SGI support, coding flags, legacy and MCS rate bitmaps, MPDU length, and TXOP. Firmware later reports rate and AMSDU changes with `iwl_tlc_update_notif`. Debug commands can force rates or adjust aggregation/TPC/RTS behavior. TX/RX status paths encode and decode `rate_n_flags` with the masks in this header.

## Dependencies

The header includes Linux bitfield, type, and bit helpers plus local `mac.h`. It depends on `AC_NUM` and related MAC definitions, and it is included by `location.h` for rate/antenna masks used in FTM responder flags and notifications.

## Integration Points

It integrates with station configuration, TX path rate selection, RX status decoding, link-quality retry programming, debug/diagnostic tooling, FTM/location rate reports, and HE/EHT/UHR capability handling.

## Risks

The bit layout changed between older and newer `rate_n_flags` formats, so callers must use masks matching the firmware/status version. Some rate indexes overlap legacy and HT meanings by design. `ht_rates` element width changes from 16-bit to 32-bit in later TLC command versions. A suspicious macro definition `LQ_SS_STBC_ALLOWED_MSK` refers to itself rather than the position macro, so users should verify actual use carefully.

## Test/Build Signals

Build validation comes from rate-control, TX status, and TLC users compiling against these macros and packed structs. Runtime signals include firmware accepting TLC configs, update notifications carrying expected flags, correct displayed/decoded rates across legacy through UHR modes, and stable aggregation/TPC/debug behavior.
