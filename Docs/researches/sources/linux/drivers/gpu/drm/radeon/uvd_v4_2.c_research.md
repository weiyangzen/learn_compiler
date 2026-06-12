# Research: sources/linux/drivers/gpu/drm/radeon/uvd_v4_2.c

## Purpose
`uvd_v4_2.c` implements UVD 4.2 resume memory-controller setup. It handles the newer firmware-header format and programs UVD cache ranges and high-address extension registers for CIK-era Radeon devices.

## Important APIs/Data Structures
- `uvd_v4_2_resume()` is the file’s public entry point.
- It uses `rdev->uvd.gpu_addr`, `rdev->uvd_fw->size`, `rdev->uvd.max_handles`, and `rdev->uvd.fw_header_present`.
- Hardware registers include `UVD_VCPU_CACHE_OFFSET0/1/2`, `UVD_VCPU_CACHE_SIZE0/1/2`, `UVD_LMI_ADDR_EXT`, `UVD_LMI_EXT40_ADDR`, and `UVD_GP_SCRATCH4`.

## Control Flow
- If the firmware header is present, the firmware cache offset skips the first `0x200` bytes; otherwise it starts at the base UVD GPU address.
- It programs firmware, heap, and stack/session cache windows in 8-byte units.
- It sets address extension registers from bits 28-39 of the UVD BO address.
- When a firmware header exists, it writes the maximum handle count to `UVD_GP_SCRATCH4`.

## Dependencies
- Includes `linux/firmware.h`, `radeon.h`, `radeon_asic.h`, and `cikd.h`.
- Uses shared Radeon UVD memory size constants and MMIO access macros.

## Integration Points
- Used by the Radeon CIK UVD resume path.
- Complements common firmware loading and UVD start/ring logic implemented elsewhere.
- Communicates firmware metadata through the scratch register when using the newer firmware format.

## Risks
- Header offset handling is critical; starting firmware at the wrong address prevents VCPU boot.
- Scratch register programming is conditional on firmware format and may affect maximum session handling.
- No family switch is present in this file, so generation selection must be correct in the caller.

## Test/Build Signals
- Build signal is successful Radeon CIK UVD compilation.
- Runtime signals include successful UVD resume/start and decode session creation with both old and headered firmware formats.
