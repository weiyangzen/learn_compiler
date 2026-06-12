# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf.c

## Purpose
`xe_gt_sriov_pf.c` is the per-GT SR-IOV Physical Function coordinator. It allocates PF/VF metadata, initializes PF service/control/config/policy/migration modules, programs PF hardware support, sanitizes VF scratch state, and restarts PF SR-IOV state after GT reset.

## Important APIs and Data Structures
Public APIs include `xe_gt_sriov_pf_init_early`, `xe_gt_sriov_pf_init`, `xe_gt_sriov_pf_init_hw`, `xe_gt_sriov_pf_sanitize_hw`, `xe_gt_sriov_pf_stop_prepare`, `xe_gt_sriov_pf_restart`, `xe_gt_sriov_pf_wait_ready`, and `xe_gt_sriov_pf_sched_groups_enabled`. Important state lives in `gt->sriov.pf`, including the flexible VF metadata array and restart worker.

## Control Flow
Early init allocates metadata for PF plus all VFs, initializes PF service and control, and initializes the restart worker. Late init initializes provisioning config, policy, migration, and managed worker cleanup. Hardware init enables VF GGTT guest updates on platforms that need it and updates PF service state. Stop preparation cancels pending restart work. Reset restart queues a worker on the device SR-IOV workqueue with a runtime PM reference; the worker reruns PF config and control restart and then releases the reference.

## Dependencies
This file depends on DRM managed cleanup, GuC and register definitions, GT helpers, PF config/control/helpers/migration/policy/service modules, SR-IOV logging, GuC submit stopped-state checks, MMIO, and runtime PM.

## Integration Points
`xe_gt.c` invokes PF early init, PF init, hardware init, stop preparation during reset, and PF restart after reset. PF provisioning in `xe_gt_sriov_pf_config.c` is initialized and restarted from here. Control and service modules are coordinated by this file but implemented elsewhere.

## Risks
Runtime PM references around queued restart work must be paired even if work is canceled or already queued. Restart is asynchronous after GT reset, so callers needing stable PF state must use `xe_gt_sriov_pf_wait_ready`. Hardware scratch sanitization writes through VF MMIO views and must select media versus main scratch registers correctly. Functions assert PF context but are compiled out or stubbed depending on PCI IOV configuration via the header.

## Test and Build Signals
Build coverage should include `CONFIG_PCI_IOV` enabled and disabled. Runtime signals include successful PF init on SR-IOV-capable devices, restart worker completion after GT reset, no runtime PM leak on cancel/fini, and cleared VF scratch registers during VF sanitize.
