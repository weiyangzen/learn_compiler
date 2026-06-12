# Research: sources/linux/drivers/gpu/drm/radeon/radeon_ucode.h

## Purpose
- Defines Radeon microcode size constants, SMC load-address constants, and shared firmware header layouts.
- Declares firmware header print and validation helpers implemented in `radeon_ucode.c`.

## Important APIs/Data Structures
- CP, MEC, RLC, MC, SDMA, and SMC size macros encode expected firmware payload sizes for many ASIC families.
- `struct common_firmware_header` defines the common header fields: total size, header size/version, IP version, ucode version, payload size/offset, and CRC.
- Versioned headers include `mc_firmware_header_v1_0`, `smc_firmware_header_v1_0`, `gfx_firmware_header_v1_0`, `rlc_firmware_header_v1_0`, and `sdma_firmware_header_v1_0`.
- `union radeon_firmware_header` reserves a fixed 0x100-byte header view and overlays all known header formats.
- Function prototypes expose print helpers and `radeon_ucode_validate()`.

## Control Flow
- This header has no executable flow.
- Firmware loaders include it to select expected sizes, cast loaded firmware data, and call validation or debug print helpers.

## Dependencies
- Uses fixed-width integer types expected from kernel/Radeon include context.
- Depends on firmware consumers honoring little-endian field encodings when reading these structs.

## Integration Points
- Included by `radeon_ucode.c` and `radeon_uvd.c`; ASIC-specific microcode loaders elsewhere can also consume the constants and structures.
- Firmware blobs loaded through Linux firmware APIs are interpreted according to these layouts.

## Risks
- Size constants are hardware- and firmware-version-specific; incorrect constants can reject valid firmware or allow truncated firmware.
- Header structs describe binary file formats, so packing/alignment assumptions must match compiler and firmware layout expectations.
- `union radeon_firmware_header` assumes 0x100 bytes is enough for all supported fixed headers.

## Test/Build Signals
- Build validates that all consumers see the same firmware header ABI.
- Runtime signals include successful firmware load, size checks, and no unknown-version errors in firmware debug logs.
