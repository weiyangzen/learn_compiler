# Research: sources/linux/drivers/gpu/drm/msm/msm_drv.c

## Purpose
Implements the top-level msm DRM driver lifecycle, UAPI ioctl dispatch, GEM/fence submitqueue entry points, DRM driver objects, component binding, GPU/KMS split mode, and module registration for msm display/GPU subdrivers.

## Important APIs and Data Structures
Important public functions are `msm_drv_probe()`, `msm_gpu_probe()`, `msm_gpu_remove()`, `msm_context_vm()`, `msm_gpu_no_components()`, and `msm_disp_drv_should_bind()`. Local driver instances are `msm_driver`, `msm_kms_driver`, and `msm_gpu_driver`. The UAPI table `msm_ioctls[]` covers parameter get/set, GEM allocation/info/prep/fini/madvise/submit, fence wait, submitqueue management, and VM_BIND.

## Control Flow
Module init registers mdp/dpu/dsi/hdmi/dp/adreno/mdp4/mdss subdrivers unless `modeset=0`. Probe allocates `struct msm_drm_private`, adds display and GPU components from device tree, sets DMA mask, and registers a component master. Bind calls `msm_drm_init()`, which allocates `drm_device`, initializes GEM object lists/LRUs/stall state, binds components or GPU ops, initializes shrinker and KMS, registers DRM, initializes late debugfs, and post-initializes KMS. Open lazily loads the GPU and creates an msm context. Ioctls validate flags/handles, call GEM helpers, GPU callbacks, submitqueue helpers, and fence waits. Uninit unregisters DRM/KMS, cleans shrinker/debugfs, unbinds components, and releases the DRM device.

## Dependencies
Depends on DRM core, ioctl and file helpers, component framework, device tree graph parsing, DMA mask setup, fault injection, msm GEM/GPU/KMS helpers, submitqueue and VM_BIND implementations outside this subset, and all registered subdrivers.

## Integration Points
This is the central integration file for msm DRM. It wires the UAPI to `msm_gem.c`, `msm_gem_prime.c`, GPU-specific callbacks, submitqueue code, KMS init/uninit, debugfs, and component-bound display/GPU devices. Module parameters control modeset enablement, display/GPU separation, dumpstate, and MDP5/DPU preference.

## Risks
Initialization and error unwinding span many subsystems; partial init must keep `ddev->registered`, KMS presence, shrinker, and component binding balanced. `msm_ioctl_gem_new()` computes promoted cache flags but passes `args->flags`, so flag promotion behavior should be reviewed carefully before changing. `msm_context_vm()` lazily creates VM state and assumes it remains valid for context lifetime. UAPI validation must remain strict for flags, padding, metadata size, and VM_BIND conflicts. Component matching from device tree can omit unavailable endpoints by design.

## Test and Build Signals
Build signals include successful registration for combined and split GPU/KMS driver configurations. Runtime checks should cover DRM device creation, render node opening, all ioctls with valid/invalid arguments, GEM metadata set/get, IOVA get/set with and without VM_BIND, submitqueue create/query/close, fence wait timeout/boost, component bind/unbind, and module parameter combinations.
