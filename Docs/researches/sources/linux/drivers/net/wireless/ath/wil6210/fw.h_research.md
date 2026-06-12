# Research: sources/linux/drivers/net/wireless/ath/wil6210/fw.h

## Purpose

`fw.h` defines the on-disk/in-memory record format used by wil6210 firmware and board files. It is the contract consumed by the firmware loader in `fw_inc.c` and produced by firmware packaging tools.

## Important APIs and Data Structures

- `WIL_FW_SIGNATURE` and `WIL_FW_FMT_VERSION` define the accepted file header signature and maximum format version.
- `enum wil_fw_record_type` enumerates comment, data, fill, action, verify, file header, direct write, gateway data, and gateway data4 records.
- `struct wil_fw_record_head` prefixes every record with type, flags, and payload size.
- `struct wil_fw_record_data`, `wil_fw_record_fill`, `wil_fw_record_direct_write`, `wil_fw_record_gateway_data`, and `wil_fw_record_gateway_data4` describe loadable writes into device memory or gateway-accessed targets.
- Comment record variants carry capabilities, concurrency combinations, and board-file address metadata through magic values such as `WIL_FW_CAPABILITIES_MAGIC`, `WIL_FW_CONCURRENCY_MAGIC`, and `WIL_BRD_FILE_MAGIC`.
- `struct wil_fw_record_file_header` carries signature, CRC, version, data length, and a comment that can include `WIL_FW_VERSION_PREFIX`.

## Control Flow

This header has no executable control flow. Its layout controls how `fw_inc.c` verifies a file, walks records, dispatches handlers by `type`, extracts firmware capabilities, and redirects board-file data records to addresses advertised by the firmware file.

## Dependencies

The structures rely on Linux fixed-width little-endian types and flexible array support. Their ABI depends on exact field order and sizing, so consumers must use little-endian conversion and size checks before dereferencing variable-length payloads.

## Integration Points

`fw_inc.c` includes this header and uses every record type to verify, parse, and load firmware/board files. `main.c` indirectly depends on these definitions through firmware reset/load. cfg80211 interface-combination setup receives parsed concurrency records from the firmware loader.

## Risks

Any layout change is a firmware file format change and can break existing images. Variable-length records carry truncation and alignment risk, especially concurrency and gateway records. New record types must be added with loader dispatch logic or `wil_fw_handle_record()` will reject them.

## Test and Build Signals

Build signals are successful compilation of packed firmware structures against the loader. Runtime signals include accepting files with the expected signature/version/CRC, rejecting unaligned or truncated records, extracting firmware version comments, and correctly populating firmware capabilities and board metadata.
