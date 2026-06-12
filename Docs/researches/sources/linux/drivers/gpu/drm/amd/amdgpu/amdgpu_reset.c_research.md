# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_reset.c

## Purpose
This file implements reset dispatch and reset-domain support for AMDGPU, including a special XGMI reset-on-init flow. It chooses ASIC-specific reset initialization/finalization, invokes reset-handler phases, manages reset-domain lifetime/locking, and formats reset cause descriptions.

## Important APIs/Data Structures
Exported functions include `amdgpu_reset_init`, `amdgpu_reset_fini`, `amdgpu_reset_prepare_hwcontext`, `amdgpu_reset_perform_reset`, `amdgpu_reset_do_xgmi_reset_on_init`, `amdgpu_reset_create_reset_domain`, `amdgpu_reset_destroy_reset_domain`, reset-domain lock/unlock helpers, `amdgpu_reset_get_desc`, and `amdgpu_reset_in_recovery`. The file defines `xgmi_reset_on_init_handler`, an `amdgpu_reset_handler` for `AMD_RESET_METHOD_ON_INIT`.

## Control Flow
The XGMI-on-init path validates a multi-device reset list, prepares hardware context by unregistering GPU instances and suspending each valid non-display IP block, queues reset work for each device in parallel, waits for completion, then restores hardware context through `amdgpu_device_reinit_after_reset` and KFD initialization for devices not yet initialized. Generic reset init/fini switch on MP1 IP version and call the relevant ASIC reset module. Generic prepare/perform helpers retrieve a reset handler from `adev->reset_cntl` and call its phase callbacks. Reset domains allocate a single-thread workqueue, initialize atomics and an RW semaphore, and are destroyed by kref release.

## Dependencies
The implementation depends on `amdgpu_reset.h`, ASIC reset modules for Aldebaran, Sienna Cichlid, and SMU v13.0.10, IP block suspend/reinit helpers, XGMI reset work, KFD initialization helpers, workqueues, krefs, atomics, and RW semaphores.

## Integration Points
GPU recovery, XGMI hive reset, per-ASIC reset modules, KFD, VCN backup, workqueue scheduling, and reset-domain locking all meet here. Register access code and other reset-sensitive paths use reset-domain semaphores and status atomics initialized by this layer.

## Risks
`amdgpu_reset_prepare_hwcontext` and `amdgpu_reset_perform_reset` assume selected handlers provide the called callbacks; a partially populated handler can fault. The XGMI prepare function returns `r` even when no loop iteration failed, relying on loop execution to initialize it. Parallel reset work must correctly report `asic_reset_res`; otherwise restore may proceed after a failed hardware reset. Domain workqueue allocation failure must release the partially allocated domain.

## Test/Build Signals
Build signals include matching reset handler structures and ASIC-specific init/fini symbols. Runtime signals include reset-on-init over multi-device XGMI lists, reset-domain lock contention, user/RAS/job reset descriptions, and recovery state checks through `AMDGPU_INIT_LEVEL_RESET_RECOVERY`.
