# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_provision.c

## Purpose
Implements PF-side SR-IOV provisioning policy and resource application for execution quantum, preemption timeout, scheduling priority, and VRAM/LMEM quotas across all GTs and tiles.

## Important APIs/Data Structures
Exports `xe_sriov_pf_provision_vfs()`, `xe_sriov_pf_unprovision_vfs()`, `xe_sriov_pf_provision_set_mode()`, bulk apply helpers, per-VF apply helpers, and per-VF query helpers. It operates on `xe->sriov.pf.provision.mode`, `xe_gt_sriov_pf_config_*`, `xe_gt_sriov_pf_policy_*`, `xe_lmtt_page_size()`, and the PF master mutex.

## Control Flow
Auto mode provisions enabled VFs fairly on each GT and releases them when disabled. Custom mode is entered by callers that directly alter provisioning; returning to auto mode is rejected while VFs are enabled and otherwise releases all allocations. Query paths iterate GTs or tiles and report `-EUCLEAN` if replicated provisioning state differs.

## Dependencies
Depends on SR-IOV PF helpers, GT config and policy modules, tile/GT iteration macros, LMEM translation-table alignment, GuC scheduling priority constants, and SR-IOV logging.

## Integration Points
PF sysfs and debugfs call these helpers to implement administrative provisioning controls. VF enable/disable paths use the auto provision/unprovision hooks, and tile/GT configuration modules apply the actual hardware/FW state.

## Risks
Cross-tile inconsistency can leak through if callers bypass the master mutex or if one GT update fails after earlier GTs succeeded. VRAM quotas are rounded per tile using LMTT page size, so user-visible totals can differ from raw input unless callers account for alignment.

## Test/Build Signals
Build requires PF SR-IOV, GT config, policy, and LMTT symbols. Runtime coverage should exercise auto/custom mode transitions, VFs enabled rejection, per-GT query mismatch, multi-tile VRAM rounding, and partial failure propagation.
