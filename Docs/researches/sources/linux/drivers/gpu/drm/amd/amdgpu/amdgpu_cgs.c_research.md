# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_cgs.c

## Purpose
This file implements the AMDGPU adapter for the CGS interface used by older power-management/firmware consumers. It wraps register access, indirect register access, firmware ID conversion, firmware metadata lookup, SMU firmware loading, and CGS device creation/destruction.

## Important APIs/Data Structures
- `struct amdgpu_cgs_device` embeds `struct cgs_device` and stores the backing `struct amdgpu_device`.
- `amdgpu_cgs_ops` provides `.read_register`, `.write_register`, `.read_ind_register`, `.write_ind_register`, and `.get_firmware_info`.
- Public lifecycle functions are `amdgpu_cgs_create_device()` and `amdgpu_cgs_destroy_device()`.
- `fw_type_convert()` maps CGS firmware IDs to AMDGPU internal ucode IDs, with special MEC JT2 handling for VI-era ASICs.
- `amdgpu_get_firmware_version()` returns already-recorded firmware versions from SDMA/GFX fields.
- `amdgpu_cgs_get_firmware_info()` fills `struct cgs_firmware_info` for non-SMU firmware already loaded into `adev->firmware.ucode[]` or for SMU/SMU_SK firmware loaded from named firmware files.

## Control Flow
- Register accessors cast the generic CGS device back to `amdgpu_device` and call AMDGPU direct or indirect register macros. Unsupported audio endpoint indirect space logs an error; default spaces call `BUG()`.
- Non-SMU firmware info conversion checks the internal ucode slot, reads common/gfx firmware headers, computes kernel pointer, image size, MC address, version, feature version, and special jump-table offsets for MEC JT entries.
- SMU firmware info first chooses a firmware filename from ASIC type, PCI device, revision, and SMU/SK type. It requests firmware if not already loaded, optionally registers it for PSP loading, reads the SMC firmware header, records PM firmware version, and fills image metadata.
- Device creation allocates the wrapper, installs ops, and stores `adev`. Destruction simply frees it.

## Dependencies
- Depends on AMDGPU register macros, firmware storage in `adev->firmware` and `adev->pm`, AMDGPU ucode request/release helpers, firmware header definitions, ASIC ID helpers, PCI device/revision fields, and DRM logging.
- Exposes a generic `struct cgs_device` interface expected by CGS consumers.

## Integration Points
- Legacy power-management or SMU code can create a CGS device to access AMDGPU registers and firmware images through the CGS abstraction.
- Firmware loading integrates with the AMDGPU firmware loader and PSP load accounting when `adev->firmware.load_type == AMDGPU_FW_LOAD_PSP`.
- SMU firmware filename selection ties ASIC-specific board/revision quirks to the firmware blobs under `amdgpu/*.bin`.

## Risks
- Firmware filename selection is highly ASIC/revision-specific; missing a revision can load the wrong SMU firmware or reject a supported ASIC.
- `BUG()` on unknown indirect register spaces is fatal; callers must only pass supported `enum cgs_ind_reg` values.
- Non-SMU firmware info assumes loaded firmware header layouts match `gfx_firmware_header_v1_0`.
- MEC JT image size and address calculations depend on header offsets and page alignment; mistakes can hand CGS consumers wrong jump-table ranges.
- SMU firmware request failure releases `adev->pm.fw`; callers must handle error returns before using firmware metadata.

## Test/Build Signals
- Build coverage should include legacy CGS consumers and all firmware header definitions.
- Runtime signals include successful CGS device allocation, register reads/writes through CGS ops, firmware info queries for SDMA/CP/RLC and SMU/SMU_SK, and correct firmware filename selection for supported ASICs.
- Failure tests should include unsupported firmware IDs, missing firmware blobs, unsupported ASIC type for SMU firmware, and unsupported indirect register spaces.
