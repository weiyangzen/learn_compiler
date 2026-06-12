# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/qlink.h

## Purpose
`qlink.h` is the wire-protocol contract between the qtnfmac host driver and Quantenna firmware. It defines QLINK protocol versioning, common message headers, command and response payloads, asynchronous event formats, TLV identifiers, and packed data structures used to move cfg80211/mac80211 state across the control transport.

## Important APIs/data structures
- Version and framing macros: `QLINK_VER()`, `QLINK_VER_MAJOR()`, `QLINK_VER_MINOR()`, `QLINK_PROTO_VER`, `QLINK_ALIGN`, `QLINK_MACID_RSVD`, and `QLINK_VIFID_RSVD`.
- Common message types: `enum qlink_msg_type` and `struct qlink_msg_header` distinguish commands, command responses, and events.
- Capability and mode enums: `enum qlink_hw_capab`, `enum qlink_iface_type`, `enum qlink_channel_width`, `enum qlink_band`, `enum qlink_dfs_regions`, and station/security/channel flag enums.
- Command ABI: `struct qlink_cmd` plus command-specific payloads such as `qlink_cmd_init_fw`, `qlink_cmd_manage_intf`, `qlink_cmd_connect`, `qlink_cmd_start_ap`, `qlink_cmd_scan`, `qlink_cmd_reg_notify`, key-management commands, power-management commands, WoWLAN commands, and network-device upper-event commands.
- Response ABI: `struct qlink_resp` plus `qlink_resp_get_hw_info`, `qlink_resp_get_mac_info`, `qlink_resp_band_info_get`, `qlink_resp_get_sta_info`, `qlink_resp_channel_get`, and related response payloads.
- Event ABI: `struct qlink_event` plus station, BSS, management-frame, scan, radar, external-auth, MIC-failure, and OWE update events.
- TLV ABI: `enum qlink_tlv_id`, `struct qlink_tlv_hdr`, fixed-header static assertion, regulatory/channel/IE/iftype/statistics TLVs, and variable-length payload structs.

## Control flow
This header contains no executable control flow. Runtime flow is driven by other qtnfmac files that allocate SKBs, place a `qlink_cmd` or event/response header at the start, append fixed payloads and TLVs, and then validate `type`, `len`, `cmd_id`, `seq_num`, `macid`, and `vifid` when packets return from firmware.

## Dependencies
The file depends directly on `<linux/ieee80211.h>` for 802.11 capability structures and constants. It also relies on kernel integer/endian types (`__le16`, `__le32`, `__le64`), `BIT()`, `ETH_ALEN`, `__packed`, `offsetof()`, `static_assert()`, and flexible arrays supplied by normal kernel include context.

## Integration points
- `trans.c` uses `qlink_msg_header`, `qlink_cmd`, `qlink_resp`, and `qlink_event` to route inbound control packets and match synchronous responses.
- `qlink_util.c` translates between these wire-level enums/structs and cfg80211/mac80211 structures.
- qtnfmac command builders and event handlers depend on the command IDs, event IDs, TLV IDs, reserved MAC/VIF IDs, and packed payload layouts defined here.
- Firmware compatibility is anchored by `QLINK_PROTO_VER_MAJOR`, `QLINK_PROTO_VER_MINOR`, and the exact packed field order.

## Risks
- This is an ABI header: changing field order, width, packing, enum numeric values, or version semantics can break firmware communication.
- Variable-length payloads require callers to validate lengths before casting or iterating TLVs.
- All multibyte wire fields are little-endian; missing `cpu_to_le*()` or `le*_to_cpu()` conversions can silently corrupt protocol state.
- Several structures embed Linux 802.11 structs directly, so upstream mac80211 layout changes can affect compatibility expectations.

## Test/build signals
- Compile coverage comes from building qtnfmac objects that include this header.
- Useful validation signals are `static_assert()` success for TLV fixed-header layout, sparse/endian warnings, and successful qtnfmac probe/firmware init negotiation.
- Runtime smoke signals include successful `QLINK_CMD_FW_INIT`, hardware/MAC info retrieval, event dispatch, and TLV parsing without length mismatch warnings.
