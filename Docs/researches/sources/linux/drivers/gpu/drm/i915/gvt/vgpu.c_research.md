# Research: sources/linux/drivers/gpu/drm/i915/gvt/vgpu.c

## Purpose
`vgpu.c` implements core Intel GVT-g vGPU lifecycle management. It initializes vGPU type definitions, creates/destroys vGPU instances, activates/deactivates them, populates the guest PVINFO page, and handles vGPU reset flows.

## Important APIs/Data Structures
- `populate_pvinfo_page()` writes the paravirtualized `vgt_if` page with magic/version, vGPU ID, capabilities, aperture/hidden GM ranges, fence count, and cursor hot-spot defaults.
- `intel_gvt_init_vgpu_types()` and `intel_gvt_clean_vgpu_types()` allocate and free mediated-device type metadata derived from static `intel_vgpu_configs`.
- Lifecycle APIs include `intel_gvt_activate_vgpu()`, `intel_gvt_deactivate_vgpu()`, `intel_gvt_release_vgpu()`, `intel_gvt_destroy_vgpu()`, `intel_gvt_create_idle_vgpu()`, `intel_gvt_destroy_idle_vgpu()`, and `intel_gvt_create_vgpu()`.
- Reset APIs include `intel_gvt_reset_vgpu_locked()` and `intel_gvt_reset_vgpu()`.
- Static vGPU configurations define low/high graphics memory, fence count, scheduling weight, EDID type, and type-name suffix.

## Control Flow
1. Type initialization computes available low/high GM after host reservations, allocates type arrays, and publishes usable mdev type names such as `GVTg_V4_*` or `GVTg_V5_*`.
2. vGPU creation allocates an ID, initializes locks/lists/radix trees/IDRs/config space, then brings up MMIO, resource allocation, PVINFO, GTT, opregion, display, submission, scheduling policy, debugfs, opregion data, EDID, and register whitelist.
3. Error paths unwind in reverse order, removing the IDR entry last before unlocking.
4. Activation sets the active status bit; deactivation clears it, waits for running workloads to finish, and stops scheduling.
5. Release deactivates the vGPU, cleans unsubmitted workloads, and releases dma-buf state.
6. Destroy removes the IDR entry, then tears down debugfs, scheduling policy, submission, display, opregion, GGTT/GTT/resources/MMIO, and dma-buf state.
7. Reset stops scheduling, waits for idleness when needed, resets submission, invalidates PPGTT/guest resources for full reset or DMLR, resets MMIO/PVINFO/display/config space, and clears reset state.

## Dependencies
- Depends on GVT core, resource, MMIO, GTT, display, opregion, sched policy, debugfs, dma-buf, and submission helpers.
- Uses i915 device queries such as `GRAPHICS_VER()`, `IS_BROADWELL()`, and `IS_BROXTON()`.
- Uses Linux `idr`, mutexes, radix tree, vmalloc allocation, and mediated-device type structures.

## Integration Points
- Calls scheduler APIs from `scheduler.c` for submission setup, workload cleanup, reset, and idle waits.
- Publishes vGPU type data for mediated-device creation.
- Populates guest-visible PVINFO used by guest drivers to discover assigned GM ranges and capabilities.
- Integrates display/opregion/EDID setup with virtual display support.

## Risks
- Creation and reset are long multi-subsystem flows; unwind ordering must match initialization ordering to avoid leaks or partially live vGPUs.
- Reset behavior differs between DMLR, full GT reset, and per-engine reset; conflating `dmlr` and `engine_mask` can drop too much or too little guest state.
- `intel_gvt_deactivate_vgpu()` temporarily releases `vgpu_lock` while waiting for idle, so callers must tolerate state changes around that wait.
- Type initialization uses available GM resource arithmetic; underflow or mismatched host reservations would expose invalid vGPU types.

## Test/Build Signals
- Build signal is successful GVT compilation with mediated-device support and all referenced subsystems enabled.
- Runtime tests should create/destroy each advertised vGPU type, activate/deactivate instances, boot a guest, perform FLR/DMLR and GT resets, and verify no active-workload warning at destroy.
- PVINFO correctness can be checked from the guest by verifying magic/version, GM ranges, fence count, and capabilities.
