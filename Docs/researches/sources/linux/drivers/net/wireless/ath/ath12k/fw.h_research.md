# Research: sources/linux/drivers/net/wireless/ath/ath12k/fw.h

## Purpose
`fw.h` defines firmware container constants, firmware IE IDs, feature-bit IDs, and public firmware map/query APIs for ath12k.

## Important APIs/data structures
Constants include `ATH12K_FW_API2_FILE` and `ATH12K_FIRMWARE_MAGIC`. `enum ath12k_fw_ie_type` identifies timestamp, feature bitmap, AMSS image, M3 image, dual-MAC AMSS image, and auxiliary microcode image IEs. `enum ath12k_fw_features` currently tracks multi-QRTR ID and MLO support, with `ATH12K_FW_FEATURE_COUNT` bounding the feature bitmap. Public APIs are `ath12k_fw_map()`, `ath12k_fw_unmap()`, and `ath12k_fw_feature_supported()`.

## Control flow
The header defines the parser contract: firmware map loads and parses the API2 container, unmap releases it, and feature checks return true only when the parsed feature bitmap is marked valid.

## Dependencies
The declarations depend on `struct ath12k_base`, firmware state stored under `ab->fw`, and `struct ath12k_fw_ie` defined in `hw.h`.

## Integration points
Boot code uses this interface before firmware image download and feature-dependent setup. Hardware/profile code supplies filenames for individual legacy images, while API2 parsing uses the IE IDs from this header to locate images inside the container.

## Risks
Feature enum ordering is ABI-like with firmware bit positions; inserting values in the middle would reinterpret existing firmware feature maps. `ATH12K_FW_FEATURE_COUNT` must remain last. Magic and filename constants must match packaged firmware exactly.

## Test/build signals
Compilation validates callers against the public API. Runtime signals include successful API2 firmware detection, populated image lengths, expected feature bitmap logs, and feature checks returning false for missing or unparsed feature IEs.
