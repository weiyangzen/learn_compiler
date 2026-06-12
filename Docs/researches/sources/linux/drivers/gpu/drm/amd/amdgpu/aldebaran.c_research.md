# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/aldebaran.c

## Purpose
`aldebaran.c` implements Aldebaran-specific reset control, centered on mode2 reset. It chooses reset handlers, suspends and restores the affected IP blocks, coordinates XGMI multi-device resets, reloads firmware, restores RAS state, and verifies recovery with ring tests.

## Important APIs/Data Structures
- Public entry points are `aldebaran_reset_init()` and `aldebaran_reset_fini()`.
- Reset state is held in `struct amdgpu_reset_control`, including `handle`, `active_reset`, `reset_work`, `reset_handlers`, and `get_reset_handler`.
- Reset execution uses `struct amdgpu_reset_context`, especially `method`, `reset_device_list`, `reset_req_dev`, and `hive`.
- `aldebaran_mode2_handler` is a `struct amdgpu_reset_handler` that wires prepare, perform, restore, and direct reset callbacks.
- `aldebaran_rst_handlers` exposes mode2 and XGMI reset-on-init handlers.

## Control Flow
`aldebaran_get_reset_handler()` selects mode2 by default for MP1 13.0.2 devices connected to the CPU over XGMI, otherwise it asks the ASIC reset-method hook. `aldebaran_mode2_prepare_hwcontext()` suspends GFX, SDMA, and sometimes IH after ungating clock and power states. `aldebaran_mode2_perform_reset()` locks each device in the reset list, marks mode2 active, executes reset directly or queues parallel work for multi-node XGMI, flushes queued work, records failures, and clears the active reset state. `aldebaran_mode2_restore_hwcontext()` sets reset-recovery init level, clears RAS error state, restores selected IPs and firmware, resumes RAS, updates XGMI topology, restores default init level, resumes interrupts, and runs IB ring tests.

## Dependencies
This file depends on reset framework headers, DPM/SMU reset and event APIs, PSP firmware loading, IP block suspend/resume callbacks, GFXHUB and RLC function tables, RAS helpers, XGMI topology helpers, KFD-related reset context types, PCI bus-master control, and kernel workqueues and mutexes.

## Integration Points
`aldebaran_reset_init()` attaches the reset controller to `adev->reset_cntl`, making it available to the generic AMDGPU recovery path. Restore integrates with firmware (`psp_load_fw_list()`), SMU events (`SMU_EVENT_RESET_COMPLETE`), RAS (`amdgpu_ras_resume()` and block late init), XGMI (`amdgpu_xgmi_update_topology()`), interrupt recovery, and ring validation.

## Risks
- The code requires a non-null reset device list and, for MP1 13.0.2, a valid hive context; wrong reset context returns `-EINVAL`.
- Multi-node XGMI reset uses queued work and flushes later, so stale `asic_reset_res` or failed queueing can affect recovery.
- Only selected firmware IDs are reloaded; missing a required ucode for a future variant could leave hardware partially restored.
- SDMA suspension is skipped for multi-AID devices, so assumptions about IP versions and AID layout matter.
- Error handling stops at the first failure, potentially leaving later devices in reset-recovery state until outer recovery handles them.

## Test/Build Signals
Build requires the Aldebaran object in the AMDGPU Makefile and all referenced reset/DPM/RAS/XGMI interfaces. Runtime signals include successful GPU recovery logs, `SMU_EVENT_RESET_COMPLETE`, RAS late-init success, XGMI topology update success on hives, and passing `amdgpu_ib_ring_tests()` after reset.
