# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/offload.h

## Purpose

This header defines a small protocol-offload notification ABI for WoWLAN/D3 related firmware events, especially stored beacon delivery after low-power operation.

## Important APIs/Data Structures

- `enum iwl_prot_offload_subcmd_ids` assigns notification IDs for `WOWLAN_WAKE_PKT_NOTIFICATION`, `WOWLAN_INFO_NOTIFICATION`, `D3_END_NOTIFICATION`, and `STORED_BEACON_NTF`.
- `MAX_STORED_BEACON_SIZE` fixes stored beacon payload capacity at 600 bytes.
- `struct iwl_stored_beacon_notif_common` carries receive metadata: system time, TSF, beacon timestamp, band, channel, rate, and byte count.
- `iwl_stored_beacon_notif_v2` contains common metadata plus beacon bytes.
- Current `iwl_stored_beacon_notif` adds `sta_id` and padding before the beacon data.

## Control Flow

Firmware emits protocol-offload notifications during or after low-power operation. For stored beacons, the driver receives `STORED_BEACON_NTF`, picks the notification version, reads common metadata, and consumes `data` up to `byte_count` within `MAX_STORED_BEACON_SIZE`. D3-end and WoWLAN info/wake packet notifications are identified here but their detailed payloads are declared elsewhere.

## Dependencies

The file depends on kernel endian/fixed-width integer types supplied by the wider iwlwifi build. It has no local includes.

## Integration Points

Stored beacon notifications feed WoWLAN resume, beacon analysis, station context association through `sta_id`, and low-power diagnostics. The subcommand IDs integrate with protocol-offload notification dispatch.

## Risks

The struct comment contains a misspelled firmware API tag, but the symbol names are clear. The key safety risk is trusting `byte_count` without clamping to `MAX_STORED_BEACON_SIZE`. Version handling matters because v2 lacks `sta_id`, while newer notifications include it.

## Test/Build Signals

Build validation is limited to consumers compiling against the definitions. Runtime signals include receiving stored beacon notifications on WoWLAN/D3 paths, correct beacon byte parsing, and no overrun when `byte_count` is malformed or larger than the fixed data buffer.
