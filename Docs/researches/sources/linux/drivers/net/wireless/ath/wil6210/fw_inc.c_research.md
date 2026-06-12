# Research: sources/linux/drivers/net/wireless/ath/wil6210/fw_inc.c

## Purpose

`fw_inc.c` implements wil6210 firmware and board-file verification, parsing, and device-memory loading. It is included by `fw.c` and contains the algorithmic firmware-loader logic while relying on the container translation unit for includes and module metadata.

## Important APIs and Data Structures

- `wil_request_firmware()` requests a firmware image, verifies each embedded file section, optionally loads records, and parses metadata.
- `wil_request_board()` requests a board image, verifies it, and loads data records using board addresses learned from firmware metadata.
- `wil_fw_verify_file_exists()` probes firmware availability.
- `wil_fw_verify()` validates alignment, file header presence, `WIL_FW_SIGNATURE`, format version, data length, and CRC.
- Record handlers include `fw_handle_comment()`, `fw_handle_data()`, `fw_handle_fill()`, `fw_handle_file_header()`, `fw_handle_direct_write()`, `fw_handle_gateway_data()`, and `fw_handle_gateway_data4()`.
- `wil_fw_handlers[]` maps record types to load and parse handlers.
- `wil->fw_capabilities`, `wil->fw_version`, `wil->brd_info`, and `wil->num_of_brd_entries` are populated from records.

## Control Flow

Firmware loading starts with `request_firmware()`, then loops through one or more verified file sections. `wil_fw_verify()` checks file-level integrity before `wil_fw_process()` walks record headers, validates record alignment and bounds, and dispatches through `wil_fw_handle_record()`. Load mode writes data/fill/direct/gateway records into validated device windows; parse mode ignores write records but still extracts comments and file headers. Board loading verifies a board file, skips its header, then writes each data record to a firmware-provided board destination rather than the record's embedded address.

## Dependencies

The loader depends on `fw.h` record layouts, Linux firmware and CRC APIs, device address translation through `wmi_buffer_block()`, IO helpers from `main.c` and `fw.c`, bitmap operations for capabilities, and cfg80211 combination construction through `wil_cfg80211_iface_combinations_from_fw()`.

## Integration Points

`main.c` calls `wil_request_firmware()` and `wil_request_board()` during `wil_reset()` when firmware is loaded. Firmware capabilities parsed here influence netdev/cfg80211 behavior, EDMA selection, interface combinations, debugfs reporting, and WMI-only boot handling in `pcie_bus.c`.

## Risks

The code processes externally supplied firmware blobs, so bounds, alignment, CRC, and address checks are critical. Gateway writes include polling with a fixed timeout and can fail hardware initialization if gateway control registers are wrong. Board files depend on firmware-provided `brd_info`; mismatch between firmware and board image can reject loading or write board data to incorrect targets. Metadata parse errors for capabilities and concurrency are often non-fatal, so callers may proceed with conservative or stale defaults.

## Test and Build Signals

Build signals include successful compilation through `fw.c` and all record structures matching `fw.h`. Runtime tests should cover valid firmware load, invalid CRC/signature/version rejection, parse-only capability extraction, board file loading both through `brd_info` and legacy firmware-path loading, and failure paths for bad device addresses or gateway timeouts.
