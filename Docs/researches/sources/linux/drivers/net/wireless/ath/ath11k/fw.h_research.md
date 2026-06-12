# Research: sources/linux/drivers/net/wireless/ath/ath11k/fw.h

## Purpose

`fw.h` defines the ath11k firmware container contract used by the firmware pre-initialization loader. It names the API-2 firmware file, magic string, information element ids, feature-id namespace, and lifecycle functions.

## Important APIs/Data Structures

- `ATH11K_FW_API2_FILE` is the preferred firmware container filename, `firmware-2.bin`.
- `ATH11K_FIRMWARE_MAGIC` is the expected API-2 container magic string.
- `enum ath11k_fw_ie_type` defines firmware information elements: timestamp, features bitmap, AMSS image, and M3 image.
- `enum ath11k_fw_features` currently contains only the sentinel `ATH11K_FW_FEATURE_COUNT`, leaving a placeholder namespace for future feature bits.
- `ath11k_fw_pre_init()` probes and parses firmware before normal device startup.
- `ath11k_fw_destroy()` releases firmware storage.

## Control Flow

Consumers call `ath11k_fw_pre_init()` during base-device startup. If API-2 firmware is found and parsed, firmware metadata and image pointers are populated in `ab->fw`; otherwise the loader falls back to API version 1 semantics. On shutdown or failure cleanup, `ath11k_fw_destroy()` releases the retained firmware object.

## Dependencies

This header depends on `struct ath11k_base` from core definitions included by its users. The IE ids must match the parser in `fw.c` and the binary firmware packaging format.

## Integration Points

The firmware definitions are used by `fw.c` and indirectly by core boot, QMI/MHI firmware transfer paths, and any later code checking `ab->fw.api_version`, image pointers, lengths, or feature bits.

## Risks

The API-2 format is parsed with strict magic and length checks. If the magic string, IE ids, or feature count are changed without synchronized parser and firmware packaging updates, boot can fall back unexpectedly or fail to expose required image sections. An empty feature enum means feature-bit expansion must be deliberate to avoid out-of-bounds assumptions.

## Test/Build Signals

Compile coverage verifies enum/prototype consistency. Runtime boot logs should show the selected firmware API version and, for API 2, recognized timestamp/features/image IEs. Failure signals include invalid magic, invalid IE length, missing AMSS/M3 sections for consumers that expect them, or firmware reference leaks on unload.
