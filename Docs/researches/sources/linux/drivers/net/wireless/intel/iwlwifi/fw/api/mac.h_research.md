# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/mac.h

## Purpose

This header defines the legacy/base MAC context firmware API shared by older MAC context commands and newer MAC configuration code. It provides MAC index limits, station constants, access categories, MAC type identifiers, QoS settings, filter/protection flags, HE station context structures, and a monitor configuration command.

## Important APIs/Data Structures

- MAC and station constants include `MAC_INDEX_AUX`, `NUM_MAC_INDEX*`, `IWL_STATION_COUNT_MAX`, and `IWL_INVALID_STA`.
- `enum iwl_ac` defines EDCA access categories used by QoS arrays.
- `enum iwl_mac_types`, `enum iwl_tsf_id`, `enum iwl_mac_protection_flags`, `enum iwl_mac_filter_flags`, and `enum iwl_mac_qos_flags` describe MAC identity, TSF selection, protection, RX filtering, and QoS behavior.
- Per-mode data structures include `iwl_mac_data_ap`, `iwl_mac_data_ibss`, `iwl_mac_data_sta`, `iwl_mac_data_go`, `iwl_mac_data_p2p_sta`, `iwl_mac_data_pibss`, and `iwl_mac_data_p2p_dev`.
- `struct iwl_ac_qos` and `struct iwl_mac_ctx_cmd` form the legacy MAC context command with a mode-specific union.
- HE support is modeled by `iwl_he_backoff_conf`, `iwl_he_pkt_ext_v1`, `iwl_he_pkt_ext_v2`, `enum iwl_he_sta_ctxt_flags`, `enum iwl_he_htc_flags`, and `iwl_he_sta_context_cmd_v1/v2/v3`.
- `struct iwl_he_monitor_cmd` configures HE air-sniffer behavior.

## Control Flow

For legacy context setup, callers fill `iwl_mac_ctx_cmd` with a context ID/color, action, type, TSF ID, addresses, rates, protection/filter/QoS flags, and the union member matching `mac_type`. HE station support is configured separately with the appropriate version of `iwl_he_sta_context_cmd_*`. Non-QoS sequence state can be queried or set through `iwl_nonqos_seq_query_cmd`.

## Dependencies

This file relies on kernel fixed-width/endian types and `BIT()` through surrounding iwlwifi API includes. It is directly included by `mac-cfg.h` and `rs.h`, making its access-category, rate, and HE definitions foundational for both MAC configuration and rate scaling.

## Integration Points

It integrates with MAC context command dispatch, station association state, AP/GO beacon timing, P2P/NAN roles, HE capabilities, MU EDCA settings, multiple-BSSID information, and monitor/sniffer paths. Newer `mac-cfg.h` reuses its QoS and HE helper definitions rather than redefining them.

## Risks

The packed unions require the caller to choose the correct mode-specific payload. Array sizing such as `ac[AC_NUM + 1]` and HE PPE dimensions must remain in sync with firmware expectations. Some comments mark obsolete or unclear fields, so blindly reusing legacy values in newer APIs can produce subtle behavior differences. HE command versions differ in PPE width support and EHT puncturing fields.

## Test/Build Signals

Compilation of old and new iwlwifi MAC paths is the primary build signal. Runtime signals include successful MAC context add/modify/remove, correct beacon timing in AP/GO/IBSS modes, expected QoS behavior, and HE station operation without firmware command version errors.
