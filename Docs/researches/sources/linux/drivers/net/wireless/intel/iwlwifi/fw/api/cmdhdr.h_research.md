# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/cmdhdr.h

## Purpose

This header defines the common iwlwifi firmware host-command headers, command ID encoding helpers, sequence field layout, and generic calibration/response payload shells.

## Important APIs/data structures

- `SEQ_TO_QUEUE()`, `QUEUE_TO_SEQ()`, `SEQ_TO_INDEX()`, `INDEX_TO_SEQ()`, and `SEQ_RX_FRAME` define queue/index extraction and unsolicited notification marking.
- `iwl_cmd_opcode()`, `iwl_cmd_groupid()`, `iwl_cmd_version()`, and `iwl_cmd_id()` pack/unpack opcode, group, and version.
- `WIDE_ID()` and `DEF_ID()` build 16-bit command identifiers.
- `struct iwl_cmd_header` is the short command/notification header.
- `struct iwl_cmd_header_wide` adds length and version for wide commands.
- `struct iwl_calib_res_notif_phy_db`, `struct iwl_phy_db_cmd`, and `struct iwl_cmd_response` provide generic payload formats.

## Control flow

The transport writes command headers before submitting host commands and reads sequence fields from responses to match completions to TX queues and command slots. Firmware-originated notifications set the unsolicited bit. Higher layers choose short or wide header formats based on command group and firmware API support.

## Dependencies

The header relies on little-endian kernel types and CPU endian conversion helpers. It is foundational for transport, firmware notification parsing, and all API headers that refer to command IDs.

## Integration points

TX completion code uses `SEQ_TO_QUEUE()` and `SEQ_TO_INDEX()` to reclaim transport rings. Command dispatch uses group/opcode/version helpers to address legacy and grouped firmware APIs. Calibration database transfer uses the PHY DB payload shells.

## Risks

Sequence bitfield definitions must stay synchronized with transport ring layout and firmware behavior. Mispacking command IDs can send valid payloads to the wrong firmware group or version. Flexible-array payloads require length validation at the receive/send call site.

## Test/build signals

Build signals are wide use across iwlwifi command paths. Runtime signals include responses matching outstanding commands, TX reclaim from the correct queue/index, and no firmware `REPLY_ERROR` for malformed command IDs.
