# Research: sources/linux/drivers/gpu/drm/radeon/radeon_ucode.c

## Purpose
- Provides helpers to print and validate Radeon firmware headers.
- Supports MC, SMC, GFX, RLC, and SDMA firmware header variants defined in `radeon_ucode.h`.
- Performs minimal firmware size validation for headered firmware blobs.

## Important APIs/Data Structures
- `radeon_ucode_print_common_hdr()` logs common firmware header fields.
- Public print helpers are `radeon_ucode_print_mc_hdr()`, `radeon_ucode_print_smc_hdr()`, `radeon_ucode_print_gfx_hdr()`, `radeon_ucode_print_rlc_hdr()`, and `radeon_ucode_print_sdma_hdr()`.
- `radeon_ucode_validate()` compares `fw->size` with little-endian `common_firmware_header.size_bytes`.
- Uses `container_of()` to reinterpret a common header as the requested versioned header type.

## Control Flow
- Each print helper logs common fields, checks `header_version_major`, and for version 1 prints the subtype-specific fields.
- Unknown major versions are logged as errors but the print helpers do not return status.
- Validation reads the common header from `fw->data` and returns 0 only when the firmware blob size matches the header's declared size.

## Dependencies
- Depends on Linux firmware API types, slab/module includes, endian conversion helpers, and DRM logging macros through Radeon headers.
- Depends on the structure definitions in `radeon_ucode.h`.

## Integration Points
- UVD initialization uses `radeon_ucode_validate()` when loading newer headered UVD firmware.
- ASIC-specific firmware load paths can call the print helpers to aid debug output for microcode blobs.
- The helpers provide shared parsing assumptions for firmware files declared with `MODULE_FIRMWARE()` in adjacent media and ASIC code.

## Risks
- Validation only checks total size; it does not verify payload offsets, header size, CRC, or subtype-specific bounds.
- Print helpers assume the caller passes a header of the matching subtype when `version_major == 1`.
- Firmware header fields are little-endian; missing conversions would misreport values on big-endian systems.

## Test/Build Signals
- Build validates firmware header struct names and endian helper usage.
- Runtime signals include successful firmware validation and useful DRM_DEBUG output during firmware load diagnostics.
