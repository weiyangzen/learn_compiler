# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.c

## Purpose
`amdgpu_isp.c` integrates the ISP hardware block into AMDGPU IP lifecycle management and exports buffer allocation helpers for an external V4L2 ISP platform device. It selects version-specific ISP callbacks, loads ISP firmware for PSP loading, and bridges ISP users to AMDGPU BO allocation APIs.

## Important APIs/Data Structures
- `isp_v4_1_0_ip_block` and `isp_v4_1_1_ip_block` publish the ISP IP block versions.
- `isp_early_init()` selects `isp_v4_1_0_set_isp_funcs()` or `isp_v4_1_1_set_isp_funcs()` and loads firmware.
- `isp_hw_init()`, `isp_hw_fini()`, `isp_suspend()`, and `isp_resume()` delegate to `struct isp_funcs`.
- `isp_user_buffer_alloc/free()` import/free ISP user DMABUF-backed BOs.
- `isp_kernel_buffer_alloc/free()` allocate/free pinned GTT kernel BOs aligned to `ISP_MC_ADDR_ALIGN`.

## Control Flow
During early IP init, the driver switches on `amdgpu_ip_version(adev, ISP_HWIP, 0)`, installs the version-specific ISP function table, sets parent/device pointers, and requests optional firmware by PSP ucode name. Hardware lifecycle callbacks are thin wrappers that call the function table if present. Exported buffer helpers validate that the platform device belongs to the AMDGPU device, fetch `isp_platform_data` through the MFD cell, then call AMDGPU BO helpers and return GPU/CPU addresses to the ISP-side driver.

## Dependencies
The file depends on Linux firmware and MFD APIs, AMDGPU firmware helpers, BO helpers, DRM error logging, `drm/amd/isp.h` platform data, and version-specific ISP headers `isp_v4_1_0.h` and `isp_v4_1_1.h`.

## Integration Points
The ISP IP block participates in AMDGPU device init, suspend, resume, and hardware fini through `amd_ip_funcs`. The exported symbols are integration points for the V4L2 ISP platform device, allowing it to allocate GPU-addressable memory through AMDGPU while remaining outside the DRM device.

## Risks
`isp_load_fw_by_psp()` treats firmware as optional at request time but `isp_early_init()` fails if loading fails. Buffer helpers rely on MFD platform data validity and parent-device matching. `isp_kernel_buffer_alloc()` checks `!cpu_addr` instead of `!*cpu_addr` after allocation, so null output pointer validation is separate from mapping success. Clockgating and powergating callbacks are no-ops, and `isp_is_idle()` always returns true.

## Test/Build Signals
Builds should verify exported symbol prototypes and ISP version headers. Runtime signals include firmware request failures, unsupported IP versions, BO allocation errors, and V4L2 ISP buffer allocation/free cycles. Suspend/resume tests should validate version-specific callbacks are installed before use.
