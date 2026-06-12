# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/location.h

## Purpose

This header defines the iwlwifi firmware location/FTM/ToF API. It is a packed wire-format contract for ranging initiator requests, responder configuration, dynamic LCI/Civic/PASN settings, aborts, CSI chunks, debug notifications, and range response notifications. The file is version-heavy because firmware supports several generations of 802.11mc/11az location flows.

## Important APIs/Data Structures

- `enum iwl_location_subcmd_ids` assigns command and notification IDs such as `TOF_RANGE_REQ_CMD`, `TOF_CONFIG_CMD`, `TOF_RANGE_ABORT_CMD`, `TOF_RESPONDER_CONFIG_CMD`, `TOF_RANGE_RESPONSE_NOTIF`, and CSI/LC/statistics notifications.
- `struct iwl_tof_config_cmd` toggles broad ToF behavior, one-sided mode, debug mode, and channel-estimation buffer requirements.
- Responder configuration is described by `enum iwl_tof_responder_cmd_valid_field`, `enum iwl_tof_responder_cfg_flags`, and versioned `iwl_tof_responder_config_cmd_v6` through current `iwl_tof_responder_config_cmd`.
- Dynamic responder data is carried by `iwl_tof_responder_dyn_config_cmd_v2` and current `iwl_tof_responder_dyn_config_cmd`, including LCI, Civic, HLTK, station address, cipher, and validity flags.
- Initiator request data uses versioned per-AP entries from `iwl_tof_range_req_ap_entry_v2` through current `iwl_tof_range_req_ap_entry`, plus request wrappers from `iwl_tof_range_req_cmd_v5` through current `iwl_tof_range_req_cmd`.
- Response status and results are encoded in `enum iwl_tof_entry_status`, `enum iwl_tof_response_status`, `iwl_tof_range_rsp_ap_entry_ntfy_*`, and `iwl_tof_range_rsp_ntfy_*`.
- Debug/sideband structures include `iwl_tof_mcsi_notif`, `iwl_ftm_responder_stats`, and variable-length `iwl_csi_chunk_notification`.

## Control Flow

The normal initiator path is: configure global ToF behavior with `TOF_CONFIG_CMD`, optionally send `TOF_RANGE_REQ_EXT_CMD`, submit `TOF_RANGE_REQ_CMD` with one or more AP entries, receive `TOF_RANGE_RESPONSE_NOTIF` containing per-AP measurements, and optionally abort via `TOF_RANGE_ABORT_CMD`. The responder path configures static responder fields with `TOF_RESPONDER_CONFIG_CMD`, updates dynamic LCI/Civic/PASN data with `TOF_RESPONDER_DYN_CONFIG_CMD`, then receives statistics/debug notifications. Version selection is external to the header: the driver must choose the struct matching the firmware command version.

## Dependencies

The header includes Linux IEEE 802.11, Ethernet, type, and bit helpers, plus local `rs.h`. It depends on `ETH_ALEN`, `IEEE80211_CCMP_PN_LEN`, `BIT()`, little-endian fixed-width types, and rate antenna masks such as `RATE_MCS_ANT_AB_MSK`.

## Integration Points

It integrates with mac80211 FTM/location handling, firmware command dispatch by location group subcommand ID, station IDs from MAC/STA configuration, channel width/band/control-position calculations, and rate reporting from the rate-scaling API. Secure 11az/PASN fields connect location ranging to key material, ciphers, and protected management frame PN tracking.

## Risks

The main risk is ABI drift: many similarly named structs differ by a few bytes or fields, and sending the wrong version can corrupt firmware interpretation. Flexible-array payloads require exact length accounting. Several fields contain packed bit subfields, so mask/shift mistakes affect bandwidth, frame format, LTF, spatial-stream, and algorithm negotiation. Security-sensitive HLTK/TK/PN fields must be populated only when their corresponding flags and station state make them valid.

## Test/Build Signals

This header has no standalone executable tests. Build signal comes from compiling iwlwifi users of the firmware API with structure sizes, enum names, and include dependencies intact. Runtime validation comes from firmware accepting range/responder commands, producing matching request IDs in notifications, returning sane per-AP statuses, and not reporting malformed request errors.
