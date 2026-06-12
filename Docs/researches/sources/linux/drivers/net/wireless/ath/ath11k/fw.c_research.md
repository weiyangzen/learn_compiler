# Research: sources/linux/drivers/net/wireless/ath/ath11k/fw.c

## Purpose

`fw.c` implements ath11k firmware pre-initialization for the API-2 container format. It requests `firmware-2.bin`, validates the container magic, walks aligned information elements, records firmware feature bits and image slices, and exposes a fallback to API version 1 when API-2 firmware is unavailable.

## Important APIs/Data Structures

- `ath11k_fw_request_firmware_api_n()` is the internal parser for a named API-N firmware container.
- `ath11k_fw_pre_init()` requests API-2 firmware and sets `ab->fw.api_version` to 2 on success or 1 on request failure.
- `ath11k_fw_destroy()` releases `ab->fw.fw`.
- Parsed state is stored in `ab->fw.fw`, `ab->fw.fw_features`, `ab->fw.amss_data`, `ab->fw.amss_len`, `ab->fw.m3_data`, and `ab->fw.m3_len`.
- The parser reads `struct ath11k_fw_ie` records with little-endian `id` and `len` fields.

## Control Flow

`ath11k_fw_pre_init()` calls the parser for `ATH11K_FW_API2_FILE`. The parser requests firmware via `ath11k_core_firmware_request()`, validates that the file starts with the null-terminated `ATH11K_FIRMWARE_MAGIC`, aligns past the magic to a 4-byte boundary, then loops over IE headers while enough bytes remain. Timestamp IEs are logged, feature IEs set bits in `ab->fw.fw_features`, AMSS/M3 IEs store pointers into the retained firmware blob, and unknown IEs are warned but skipped. Length failures release the firmware and return an error. A missing API-2 file is not fatal to `ath11k_fw_pre_init()`; it selects API 1.

## Dependencies

This file includes `core.h` and `debug.h`, uses Linux firmware lifetime APIs (`release_firmware()`), endian helpers, alignment helpers, bit operations, and ath11k logging. The AMSS/M3 pointers remain valid only while `ab->fw.fw` is retained.

## Integration Points

Core boot calls this before later firmware transfer/setup. QMI/MHI or other boot code can consume `ab->fw.amss_data` and `ab->fw.m3_data` after API-2 parsing. Debug logging reports boot-time feature and timestamp visibility. `ath11k_fw_destroy()` is exported for module/device teardown.

## Risks

The parser stores pointers into the firmware blob rather than copying image sections, so release ordering is critical. Malformed IE lengths are rejected, but trailing padding or truncated aligned IE payloads can stop parsing without necessarily being fatal after the loop. Fallback to API 1 hides API-2 request failures by design, so callers must inspect logs or `ab->fw.api_version` if API-2 features are expected.

## Test/Build Signals

Build signals include successful linkage with core firmware request and exported destroy symbol. Runtime boot logs should show failed or successful `firmware-2.bin` load, selected API version, and optional timestamp/feature/image IE discovery. Negative tests should cover short magic, bad magic, overlong IE length, and unknown IE handling.
