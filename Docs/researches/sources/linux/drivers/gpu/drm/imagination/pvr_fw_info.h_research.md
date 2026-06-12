# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_info.h

## Purpose
`pvr_fw_info.h` documents and defines the metadata trailer format appended to PowerVR firmware binaries. It lets the driver validate firmware compatibility and locate code, data, coremem, and device-info sections.

## Important APIs/data structures
The file defines `FW_BLOCK_SIZE`, `PVR_FW_INFO_MAX_NUM_ENTRIES`, `PVR_FW_INFO_VERSION`, `PVR_FW_FLAGS_OPEN_SOURCE`, enums `pvr_fw_section_id` and `pvr_fw_section_type`, and structs `pvr_fw_info_header`, `pvr_fw_layout_entry`, and `pvr_fw_device_info_header`.

## Control flow
`pvr_fw_validate()` reads `pvr_fw_info_header` from the last 4 KiB-aligned firmware block, validates versions, sizes, flags, layout-entry count, and GPU BVNC, then points `pvr_fw_device` at the layout table. `pvr_fw_get_device_info()` uses `pvr_fw_device_info_header` and the following masks/params to populate quirks, enhancements, and features.

## Dependencies
The header depends only on Linux bit, size, and type helpers. It is consumed by core firmware validation and all processor-specific firmware loaders for section IDs and section type classification.

## Integration points
Layout entries feed firmware allocation sizing, firmware segment lookup, processor boot-data setup, META LDR processing, ELF segment loading, and fixed-address data placement for MIPS firmware. Device-info masks initialize feature gating that later affects free-list sizing, SLC setup, render-target configuration, and reset/start behavior.

## Risks
The structs are a binary ABI with firmware images; changing field order, size, enum values, or versioning without coordinated firmware changes would break loading. Layout validation only checks basic address monotonicity, so loader users must still validate command-stream offsets and section bounds. `device_info_size` drives pointer arithmetic near the firmware trailer and must remain validated by callers.

## Test/build signals
Build signals are mostly ABI-size and include compatibility. Runtime signals include rejecting unsupported firmware info versions, non-open-source firmware flags, wrong GPU BVNC, invalid layout table sizes, and successful feature/quirk population before feature macros are used elsewhere.
