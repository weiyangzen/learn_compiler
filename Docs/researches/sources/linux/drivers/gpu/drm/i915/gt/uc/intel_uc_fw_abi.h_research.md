# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_uc_fw_abi.h

## Purpose
`intel_uc_fw_abi.h` describes the CSS header ABI used by GuC/HuC firmware images that are loaded by i915. It records the expected firmware blob layout and the bit definitions used to decode version, date, and time fields.

## Important APIs and Data Structures
The central structure is `struct uc_css_header`, a packed 128-byte header. Important fields include `header_size_dw`, `size_dw`, `key_size_dw`, `modulus_size_dw`, `exponent_size_dw`, `sw_version`, `vf_version`, `private_data_size`, and `header_info`. Macros such as `CSS_SW_VERSION_UC_MAJOR`, `CSS_SW_VERSION_UC_MINOR`, and `CSS_SW_VERSION_UC_PATCH` define version extraction masks.

## Control Flow
This header has no executable flow. Consumers cast firmware data to `struct uc_css_header`, validate size fields, compute uCode and RSA ranges, and decode version fields. A `static_assert` verifies the ABI header remains 128 bytes.

## Dependencies
It depends only on Linux integer types and build assertions. It is included by the firmware lifecycle header/source and therefore forms part of the GuC/HuC binary contract.

## Integration Points
`intel_uc_fw.c` uses the structure to validate firmware blobs, compute upload size, locate RSA data, fill selected firmware versions, and derive GuC submission ABI versions. Other uC components rely indirectly on the parsed values.

## Risks
Any mismatch between this packed layout and actual firmware layout can cause bad version checks, incorrect DMA sizes, or RSA copy offsets. GSC-managed binaries are explicitly different, so callers must not apply CSS parsing before accounting for their manifest and DMA start offset.

## Test and Build Signals
The main build signal is the 128-byte `static_assert`. Runtime signals come from firmware validation warnings in `intel_uc_fw.c` when CSS sizes or versions are inconsistent.
