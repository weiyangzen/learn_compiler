# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h

## Purpose

`amdgpu_ucode.h` defines AMDGPU firmware binary header formats, firmware type enumerations, aggregate firmware bookkeeping, load-type policy enums, and public helper prototypes used by AMDGPU IP blocks to request, describe, copy, and load microcode.

## Important APIs/Data Structures

- `struct common_firmware_header` is the shared prefix for AMDGPU firmware blobs: total size, header size/version, IP version, ucode version, payload size/offset, and CRC.
- Versioned headers extend the common header for MC, SMC, PSP, TA, GFX, MES, RLC, SDMA, VPE, UMSCH MM, GPU info, DMCU, DMCUB, and IMU payloads.
- `union amdgpu_firmware_header` lets code inspect a firmware blob as any supported header family and reserves a raw 256-byte view.
- `enum AMDGPU_UCODE_ID` is the central index space for all microcode components, including split components such as SDMA context/control, MEC jump tables, MES data, RS64 stacks, VPE parts, and UMSCH MM parts.
- `enum AMDGPU_UCODE_STATUS`, `enum amdgpu_firmware_load_type`, and `enum amdgpu_ucode_required` describe load status, load route, and optional/required request semantics.
- `struct amdgpu_firmware_info` tracks one ucode entry: ID, firmware pointer, MC address, CPU address, size, and TMR address parts.
- `struct amdgpu_firmware` is the per-device aggregate: descriptor array, load type, BOs, total size, PSP function table, GPU info blob, CPU/MC BO addresses, and PLDM version.

## Control Flow

IP blocks include this header to declare and fill `adev->firmware.ucode[]` entries after requesting firmware. Header structs are used to parse firmware-specific payload offsets and feature versions. The aggregate firmware flow uses `AMDGPU_UCODE_ID` as array indexes, accumulates `fw_size`, allocates a shared BO, and copies each sub-image into page-aligned regions for PSP or SMU loading.

Load-type selection is represented by the enum rather than hard-coded booleans: direct engine loading, PSP loading, SMU loading, and RLC backdoor auto loading are distinct states. Optional firmware requests can fail without aborting the device path, while required firmware failures are fatal to the caller.

## Dependencies

- `amdgpu_socbb.h` supplies SoC bounding-box related declarations required by firmware users.
- Linux firmware objects are referenced by pointer but defined by the firmware loader headers included in implementation users.
- PSP, TA, SMU, RLC, SDMA, MES, UMSCH, and display/media IP code depend on these binary layouts staying ABI-compatible with firmware files.
- The public prototypes are implemented in `amdgpu_ucode.c` and consumed throughout AMDGPU.

## Integration Points

- PSP package parsing uses `psp_fw_type`, `ta_fw_type`, `psp_fw_bin_desc`, and `UCODE_MAX_PSP_PACKAGING`.
- UMSCH MM firmware loading uses `struct umsch_mm_firmware_header_v1_0` and the UMSCH ucode IDs.
- Sysfs firmware-version reporting depends on fields in `struct amdgpu_firmware`.
- IP-version-based firmware naming and kicker-firmware detection are exposed through `amdgpu_ucode_ip_version_decode()` and `amdgpu_is_kicker_fw()`.
- The ucode loaded bit masks match SMU transfer conventions for SDMA and CP firmware status.

## Risks

- These structs describe on-disk firmware ABI. Field order, type width, and endian expectations must not drift from generated firmware images.
- `union amdgpu_firmware_header` has finite size assumptions that feed `UCODE_MAX_PSP_PACKAGING`; adding larger headers can affect package capacity calculations.
- `AMDGPU_UCODE_ID_MAXIMUM` bounds arrays in `struct amdgpu_firmware`. New IDs require corresponding copy, name, sysfs, PSP, and cleanup support.
- Some headers use flexible arrays. Callers must validate counts and total firmware size before walking descriptors.
- Several spelling quirks, such as `PSP_FW_TYPE_UNKOWN`, are ABI-visible enum names inside the driver and should not be casually renamed.

## Test/Build Signals

- Build signal: all IP blocks should compile after adding or modifying ucode IDs and header structs.
- Firmware parsing signal: debug header print functions should decode supported firmware versions without reporting unknown major/minor combinations.
- PSP package signal: descriptor counts must fit inside the firmware blob and produce expected ucode entries.
- Runtime signal: sysfs firmware version attributes and PSP/SMU firmware loading should reflect initialized `struct amdgpu_firmware_info` entries.
