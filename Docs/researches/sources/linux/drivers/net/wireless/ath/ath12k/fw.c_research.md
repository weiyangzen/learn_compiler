# Research: sources/linux/drivers/net/wireless/ath/ath12k/fw.c

## Purpose
`fw.c` loads and parses ath12k API2 firmware container files. It validates firmware magic, walks TLV-like firmware IEs, records firmware image slices, tracks feature bits, and exposes map/unmap and feature-query helpers.

## Important APIs/data structures
The private parser is `ath12k_fw_request_firmware_api_n()`. Public APIs are `ath12k_fw_map()`, `ath12k_fw_unmap()`, and `ath12k_fw_feature_supported()`. The parser consumes `struct ath12k_fw_ie` records and populates `ab->fw` fields for AMSS, M3, auxiliary microcode, dual-MAC AMSS, firmware feature bits, timestamp, API version, and firmware pointer lifetime.

## Control flow
`ath12k_fw_map()` requests `firmware-2.bin`; success selects API version 2, failure falls back to API version 1 without parsing a legacy file in this file. The parser checks the magic string including its NUL byte, aligns past padding, then loops through IEs while enough data remains. Recognized IEs populate pointers into the firmware blob or set feature bits. Errors release the firmware and clear `ab->fw.fw`.

## Dependencies
The file includes `core.h` and `debug.h`. It depends on firmware request/release helpers, endian conversions, alignment macros, bitmap helpers, and firmware constants/types from `fw.h` and `hw.h`.

## Integration points
Firmware feature flags gate later behavior through `ath12k_fw_feature_supported()`, including multi-QRTR ID and MLO support. Image pointers populated here are consumed by boot/download paths outside this file.

## Risks
Image data fields point into the retained firmware blob, so `ath12k_fw_unmap()` invalidates all slices. The loop tolerates unknown IEs but stops on malformed lengths. API1 fallback records only the version decision here, so callers must not assume API2 fields are valid unless `ab->fw.fw` and lengths were set.

## Test/build signals
Signals include boot logs showing API version, firmware timestamp/features when present, rejection of invalid magic or short images, and successful feature queries only after a valid feature IE has been parsed.
