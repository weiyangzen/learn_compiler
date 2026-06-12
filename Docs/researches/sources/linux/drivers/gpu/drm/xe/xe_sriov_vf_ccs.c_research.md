# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vf_ccs.c

## Purpose
Implements VF-side CCS metadata save/restore support for migration by creating special GuC-registered contexts, batch-buffer pools, and BO attach/detach hooks.

## Important APIs/Data Structures
Exports `xe_sriov_vf_ccs_init()`, `xe_sriov_vf_ccs_register_context()`, `xe_sriov_vf_ccs_rebase()`, `xe_sriov_vf_ccs_attach_bo()`, `xe_sriov_vf_ccs_detach_bo()`, `xe_sriov_vf_ccs_rw_update_bb_addr()`, and `xe_sriov_vf_ccs_print()`. It uses `xe_sriov_vf_ccs_ctx`, migration exec queues, LRC ring programming, `xe_mem_pool`, and BO `bb_ccs` slots.

## Control Flow
Initialization exits unless VF migration is supported, CCS batch buffers are needed, and GuC ABI is at least 1.23.0. For read/write contexts it creates a permanent migrate exec queue, allocates and syncs a BB pool, writes a ring that starts the pool batch, registers the queue with GuC as compression save/restore, and installs devm cleanup. Attach/detach adds or clears per-BO CCS copy commands through migrate helpers.

## Dependencies
Depends on MI/GPU command definitions, LRC and exec queue APIs, GuC VF queue registration, migrate CCS copy helpers, mem pools, BO structures, runtime PM, root tile selection, and SR-IOV VF migration state.

## Integration Points
Called by VF late init, BO movement/CCS management, runtime resume re-registration, post-migration GGTT rebasing, and VF debugfs printing.

## Risks
Pool sizing is based on total system RAM and CCS ratio, so large hosts can allocate sizable pools. Repeated migration requires ring head/tail reset and BB address rebasing; stale addresses or missing registration can break GuC-driven CCS restore.

## Test/Build Signals
Test non-DGFX flat-CCS VFs, unsupported GuC ABI, repeated migrations, runtime suspend/resume, BO attach/detach, and debugfs mem-pool dumps.
