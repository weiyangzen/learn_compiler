# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/rs.c

## Purpose
This file provides common rate-scaling formatting and lookup helpers for iwlwifi firmware rate values. It translates legacy rate indexes to PLCP values, exposes human-readable rate/MCS descriptions, and formats `rate_n_flags` words for debug output.

## Important APIs/Data Structures
The exported APIs are `iwl_fw_rate_idx_to_plcp`, `iwl_rate_mcs`, `iwl_rs_pretty_ant`, `iwl_rs_pretty_bw`, `rs_pretty_print_rate`, and `iwl_he_is_sgi`. Local static tables are `fw_rate_idx_to_plcp`, `rate_mcs`, `ant_name`, and `pretty_bw`. The code consumes rate bit masks such as `RATE_MCS_MOD_TYPE_MSK`, `RATE_MCS_ANT_AB_MSK`, `RATE_MCS_CHAN_WIDTH_MSK`, and modulation constants from `fw/api/rs.h`.

## Control Flow
Simple lookup functions index local tables and return strings or descriptors. `rs_pretty_print_rate` decodes antenna, bandwidth, modulation format, MCS, NSS, guard interval, STBC, LDPC, DCM, and beamforming flags. Legacy CCK/OFDM rates use the legacy rate index path; HT/VHT/HE/EHT rates share the extended formatter. `iwl_he_is_sgi` returns true only for HE SU and EXT SU encodings using the 4 LTF 0.8 GI value.

## Dependencies
The file includes mac80211 types, `fw/api/rs.h`, `iwl-drv.h`, and `iwl-config.h`. Antenna names depend on `ANT_*` masks from `iwl-config.h`. It uses kernel helpers such as `ARRAY_SIZE`, `u32_get_bits`, `scnprintf`, and `fallthrough`.

## Integration Points
The exported helpers are available to iwlwifi op modes and debug paths that need to log, trace, or display firmware rate encodings. The functions are namespace-exported through `IWL_EXPORT_SYMBOL` for other iwlwifi modules.

## Risks
The table lookup functions do not validate negative indexes and only some string helpers validate upper bounds, so callers must pass firmware-defined indexes. Adding new bandwidths, antennas, modulation types, or rate indexes requires updating the static tables and formatter. Misinterpreting HE GI/LTF bits would produce misleading debug output.

## Test/Build Signals
Build coverage should include all iwlwifi modules that import rate helpers. Unit-style tests can format representative CCK, OFDM, HT, VHT, HE, and EHT rate words, verify antenna and bandwidth fallback strings, and check `iwl_he_is_sgi` for SU, EXT SU, and non-SU HE encodings.
