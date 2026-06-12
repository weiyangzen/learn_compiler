# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c

## Purpose
This file implements common SDMA helpers for instance lookup, CSA address calculation, RAS integration, ECC IRQ dispatch, firmware metadata loading, debugfs scheduler masks, sysfs reset mask reporting, shared page-queue helpers, and per-engine SDMA reset.

## Important APIs/Data Structures
Key APIs include `amdgpu_sdma_get_instance_from_ring`, `amdgpu_sdma_get_index_from_ring`, `amdgpu_sdma_get_csa_mc_addr`, `amdgpu_sdma_ras_late_init`, `amdgpu_sdma_process_ras_data_cb`, `amdgpu_sdma_process_ecc_irq`, `amdgpu_sdma_init_microcode`, `amdgpu_sdma_destroy_inst_ctx`, `amdgpu_sdma_ras_sw_init`, `amdgpu_debugfs_sdma_sched_mask_init`, `amdgpu_sdma_sysfs_reset_mask_init/fini`, `amdgpu_sdma_get_shared_ring`, `amdgpu_sdma_is_shared_inv_eng`, and `amdgpu_sdma_reset_engine`.

## Control Flow
Lookup helpers scan `adev->sdma.instance[]` for matching GFX or page rings. CSA calculation rejects SR-IOV, VMID zero, and non-MCBP cases, then derives an address from the CSA base plus SDMA offset and instance stride. Firmware initialization requests per-instance firmware, parses header major versions 1, 2, or 3, optionally duplicates instance zero to all instances, and registers PSP ucode entries with aligned sizes. RAS setup registers the SDMA block and installs default callbacks. Debugfs scheduler mask get/set maps mask bits to `ring->sched.ready`. Engine reset stops scheduler workqueues unless the caller handles them, stops kernel queues through SDMA funcs, performs soft reset, restarts queues, force-completes fences, and restarts scheduler workqueues on success.

## Dependencies
The file depends on AMDGPU core, SDMA and RAS headers, reset support, firmware headers, PSP firmware load state, IRQ helpers, DRM scheduler workqueue controls, device sysfs, debugfs, and GC IP version macros.

## Integration Points
SDMA rings, page queues, VM invalidation sharing, GPU recovery, RAS/ECC handling, PSP firmware loading, user/debug scheduler controls, and per-engine reset flows all integrate here.

## Risks
Firmware duplication rejects nonzero instances and newer header layouts in specific combinations. `amdgpu_sdma_destroy_inst_ctx` zeroes all instances, so callers must not retain ring pointers after failure cleanup. Scheduler mask changes directly flip readiness and can disable all but at least one bit. Engine reset only restarts scheduler queues on successful reset, leaving failure handling to higher-level recovery.

## Test/Build Signals
Runtime signals include SDMA firmware request success, populated firmware/feature versions, PSP ucode table growth, ECC IRQ dispatch into RAS, debugfs `amdgpu_sdma_sched_mask` behavior on multi-instance devices, sysfs `sdma_reset_mask`, and successful isolated SDMA engine reset.
