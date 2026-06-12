# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_uvd.c

## Purpose
`amdgpu_uvd.c` implements legacy UVD video decode support: firmware selection/loading, VCPU BO allocation, suspend/resume state preservation, session handle tracking, command stream validation/patching, kernel create/destroy messages, idle power management, and IB self-tests.

## Important APIs/Data Structures
- `struct amdgpu_uvd_cs_ctx` tracks command parser state, current registers, DATA0/DATA1 indices, whether a message command was seen, and minimum buffer sizes.
- `amdgpu_uvd_sw_init/sw_fini` load firmware, determine firmware capabilities, allocate per-instance VCPU BOs, initialize handle arrays, and create the shared message IB BO.
- `amdgpu_uvd_prepare_suspend/suspend/resume` preserve or restore VCPU memory and handle RAS-triggered state loss.
- `amdgpu_uvd_ring_parse_cs` validates UVD IBs, enforces message-first ordering, patches GPU addresses, and validates buffer sizes.
- `amdgpu_uvd_get_create_msg` and `amdgpu_uvd_get_destroy_msg` generate kernel messages for tests and cleanup.
- `amdgpu_uvd_ring_begin_use/end_use` manage clocks and power gating around ring submissions.
- `amdgpu_uvd_ring_test_ib` submits create/destroy messages and waits on fences.

## Control Flow
Initialization chooses firmware by ASIC type, requests it, derives handle limits and feature flags from the firmware header, allocates VCPU BOs for unharvested instances, and prepares an IB BO. Command submission parsing runs over CP packets; old 32-bit-addressed UVD performs a first pass to force buffers into the low UVD segment, then a second pass patches addresses and validates message/decode/feedback/context buffer sizes. Session create, decode, and destroy messages update atomic handle slots associated with the submitting DRM file.

## Dependencies
This file depends on firmware loading, DRM scheduler entities, AMDGPU BO/TTM placement, command submission mapping lookup, AMDGPU rings/jobs/IBs/fences, PM/DPM clock controls, power/clock gating IP hooks, RAS interrupt state, and UVD register definitions.

## Integration Points
UVD integrates with `adev->uvd` state declared in `amdgpu_uvd.h`, ring scheduler setup, DRM file cleanup via `amdgpu_uvd_free_handles`, suspend/resume, GPU reset recovery, and power management. It also interacts with command submission by setting `job->vm = NULL` for legacy parser behavior.

## Risks
Legacy address constraints are fragile: non-64-bit UVD requires buffers not to cross 256 MB boundaries and message/feedback buffers to share the VCPU segment. Parser failures must release newly allocated handles to avoid session leaks. Firmware version gates affect max handles and context-buffer sizing. Suspend does not fully support active sessions on all hardware, and RAS events can invalidate saved VCPU state.

## Test/Build Signals
Build signals include firmware names in `MODULE_FIRMWARE`, UVD register macros, BO placement APIs, and scheduler entity APIs. Runtime signals include firmware version logs, successful `amdgpu_uvd_ring_test_ib`, valid create/decode/destroy CS submissions, handle cleanup on file close, no idle work while fences are outstanding, and correct power-gating transitions after idle timeout.
