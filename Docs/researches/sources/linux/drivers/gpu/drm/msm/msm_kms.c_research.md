# Research: sources/linux/drivers/gpu/drm/msm/msm_kms.c

## Purpose
This file implements common KMS lifecycle, IRQ, vblank, display VM, suspend/resume, shutdown, and post-init plumbing for the MSM DRM display stack.

## Important APIs/Data Structures
Important functions are `msm_crtc_enable_vblank()`, `msm_crtc_disable_vblank()`, `msm_kms_init_vm()`, `msm_drm_kms_init()`, `msm_drm_kms_post_init()`, `msm_drm_kms_unregister()`, `msm_drm_kms_uninit()`, `msm_kms_pm_prepare()`, `msm_kms_pm_complete()`, and `msm_kms_shutdown()`. `struct msm_vblank_work` defers vblank enable/disable to the KMS workqueue. Static mode config callbacks wire framebuffer creation and atomic commit helpers.

## Control Flow
KMS init removes conflicting firmware framebuffers, initializes display snapshot support, calls the backend `kms_init`, sets mode config helpers, initializes backend hardware, creates per-CRTC event workers, initializes vblank, and installs IRQs under runtime PM. Vblank requests allocate work items and queue backend enable/disable calls. Uninit flushes pending work, destroys event workers, finalizes polling and snapshots, uninstalls IRQs, and destroys the backend.

## Dependencies
It depends on DRM mode config, atomic helpers, vblank, client setup, KMS backend hooks, MSM GEM VM creation, MSM IOMMU display helpers, and display snapshot support.

## Integration Points
Backend display drivers provide `struct msm_kms_funcs`. Display IOMMU faults call `msm_kms_fault_handler()`, which captures a display snapshot once per attach. The platform driver calls init/uninit/register/shutdown hooks during DRM device lifecycle.

## Risks
Vblank enable/disable is asynchronous, so uninit must flush the workqueue before IRQ uninstall. IRQ install must call backend pre/post hooks in order. Display VM initialization accepts IOMMUs from either MDP/DPU or MDSS nodes and must destroy the MMU if VM creation fails.

## Test/Build Signals
Signals include KMS probe success, vblank initialization, IRQ install/uninstall logs, atomic suspend/resume behavior, display snapshot capture on IOMMU fault, and post-init creation of polling/client helpers.
