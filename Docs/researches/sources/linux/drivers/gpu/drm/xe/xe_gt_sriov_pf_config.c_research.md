# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_config.c

## Purpose
`xe_gt_sriov_pf_config.c` is the SR-IOV PF provisioning engine for per-GT VF resources. It allocates, releases, sanitizes, saves, restores, prints, and pushes VF configuration for GGTT, GuC context IDs, GuC doorbells, LMEM/LMTT-backed VRAM, scheduling quantum, preemption timeout, scheduling priority, and GuC threshold notifications.

## Important APIs and Data Structures
Public APIs cover resource get/set/bulk/fair provisioning for GGTT, contexts, doorbells, LMEM, exec quantum, preempt timeout, scheduling priority, thresholds, whole-VF fair provisioning, release, sanitize, push, binary save/restore, GGTT page-table save/restore, init/restart, and debug printing. The core state is `struct xe_gt_sriov_config` per PF/VF plus `struct xe_gt_sriov_spare_config`. GuC configuration is encoded as KLV dwords and pushed through `GUC_ACTION_PF2GUC_UPDATE_VF_CFG` over CT.

## Control Flow
All mutable operations take `xe_gt_sriov_pf_master_mutex(gt)`. Provisioning generally clears the old GuC config for that resource, releases old local allocation, reserves or allocates the new resource, pushes KLVs to GuC, and rolls back local state on failure. GGTT provisioning allocates `xe_ggtt_node` ranges on the primary GT and mirrors config to media GT where present. Context IDs and doorbells reserve ranges from GuC managers while respecting PF spare reservations. LMEM provisioning allocates pinned VRAM BOs, updates LMTT mappings across tiles when supported, invalidates LMTT hardware, and pushes LMEM size KLVs. Fair provisioning estimates available resources, caps them by profile values, and bulk provisions VF ranges. Save encodes non-detail KLV config; restore resets existing GuC state, releases local resources, parses KLVs, reprovisions resources, and validates mandatory config. Restart pushes PF self config and every non-empty VF config after GT reset.

## Dependencies
This file depends on SR-IOV GuC action and KLV ABIs, GTT/GGTT definitions, BO allocation and pinning, device/tile/GT helpers, PF helpers/policy/logging, GuC CT, GuC buffer cache, GuC doorbell and ID managers, KLV helpers and threshold sets, GuC submit state, LMTT, migration clear, SR-IOV mode helpers, VRAM manager/types, and WOPCM/GGTT sizing.

## Integration Points
`xe_gt_sriov_pf.c` calls config init and restart. SR-IOV control, configfs, debugfs, migration, and policy modules call the exported get/set/save/restore/print helpers. GT reset loses GuC-pushed configuration, so restart must replay self and VF KLVs. Main and media GTs coordinate GGTT and LMEM configuration across tiles.

## Risks
This file has high state-management risk: local config, resource manager reservations, GuC KLV state, GGTT assignment, LMTT mappings, and debug/migration save blobs must stay consistent. Error paths often deconfigure GuC before releasing local resources, then refresh full config; partial failures can leave old resources released but GuC not updated unless rollback is correct. LMEM provisioning has multi-tile and LMTT invalidation risk. Fair estimates rely on current holes/free memory and preliminary spare constants. Restore rejects unsupported keys on media GT and firmware-version-gated thresholds, so save/restore compatibility depends on GuC firmware and GT type. `pf_release_vf_config_ggtt` assumes a non-null GGTT node and is called from paths that should only release provisioned GGTT; unexpected empty config can expose null handling bugs.

## Test and Build Signals
The file includes `tests/xe_gt_sriov_pf_config_kunit.c` when built-in KUnit is enabled. Runtime validation should cover individual and bulk provisioning, fair provisioning, PF spare changes, resource release with and without force, sanitize clearing GGTT/LMEM, save/restore round trips, restart after GT reset, threshold firmware gating, multi-tile LMEM/LMTT updates, and debugfs/configfs print outputs. Build coverage should include debug SR-IOV and normal configs because spare/fair limits differ.
