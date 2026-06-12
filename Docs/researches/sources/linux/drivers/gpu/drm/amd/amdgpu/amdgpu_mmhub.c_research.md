# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mmhub.c

## Purpose
`amdgpu_mmhub.c` provides the common software initialization hook for MMHUB RAS. It registers the MMHUB RAS block with AMDGPU RAS infrastructure and initializes the common RAS identity stored in `adev->mmhub`.

## Important APIs/Data Structures
- `amdgpu_mmhub_ras_sw_init()` is the only function in this file.
- It uses `struct amdgpu_mmhub_ras` from the header and sets `adev->mmhub.ras_if`.
- It fills `ras_comm.name` as `"mmhub"`, `block` as `AMDGPU_RAS_BLOCK__MMHUB`, and `type` as `AMDGPU_RAS_ERROR__MULTI_UNCORRECTABLE`.

## Control Flow
The function returns success immediately if no MMHUB RAS object is present. Otherwise it registers the block through `amdgpu_ras_register_ras_block()`, logs and returns any registration error, fills the common RAS fields, stores the `ras_if` pointer, and returns success. Late initialization is intentionally left to the default RAS block late-init path.

## Dependencies
The file depends on `amdgpu.h` for device state and logging and `amdgpu_ras.h` for RAS registration and enum definitions.

## Integration Points
Device/RAS initialization calls this helper when MMHUB RAS support exists for the ASIC. Other RAS query and interrupt paths consume `adev->mmhub.ras_if` after registration. MMHUB-specific function tables and client names are defined in the header and filled elsewhere.

## Risks
The function assumes `adev->mmhub.ras` points to a valid object with an embedded `ras_block`. It uses `strcpy()` into the RAS common name buffer, relying on the destination being large enough for `"mmhub"`. There is no custom late-init behavior here, so hardware requiring special IRQ setup must provide it elsewhere.

## Test/Build Signals
Build coverage should catch RAS enum or struct changes. Runtime signals include "Failed to register mmhub ras block!" on registration failure and presence of MMHUB in RAS feature/query output when supported.
