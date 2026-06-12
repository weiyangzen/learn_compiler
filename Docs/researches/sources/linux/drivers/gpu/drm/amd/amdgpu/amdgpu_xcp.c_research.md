# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.c

## Purpose
`amdgpu_xcp.c` manages AMDGPU compute partitioning (XCP). It initializes partition descriptors, switches/query partition modes, creates auxiliary DRM devices for partitions, maps rings and schedulers to partitions, tracks open-file partition selection, coordinates KFD around partition switches, and exposes partition configuration and metrics through sysfs.

## Important APIs/Data Structures
- `amdgpu_xcp_mgr_init`, `amdgpu_xcp_init`, `amdgpu_xcp_switch_partition_mode`, `amdgpu_xcp_restore_partition_mode`, and `amdgpu_xcp_query_partition_mode` manage partition lifecycle and mode.
- Transition helpers call per-IP `prepare_suspend`, `suspend`, `prepare_resume`, and `resume` hooks through `struct amdgpu_xcp_ip`.
- DRM device helpers allocate/register/unplug partition devices and redirect IOCTLs to the primary device.
- Scheduler helpers include `amdgpu_xcp_update_partition_sched_list`, `amdgpu_xcp_select_scheds`, and `amdgpu_xcp_release_sched`.
- Sysfs exposes supported compute/NPS configs, selected `xcp_config`, resource details, per-XCP metrics, and visibility filtering for invalid partitions.

## Control Flow
Manager init allocates `amdgpu_xcp_mgr`, stores device and function hooks, optionally initializes partitions, links each XCP back to the manager, and allocates partition DRM devices. Partition init clears validity, gathers per-block IP details for each XCP, assigns ids and memory ids, sets unique ids from GFX instance data, records the mode and count, and rebuilds scheduler lists.

Mode switching locks `xcp_lock`, marks the mode transient, delegates hardware switching to manager hooks, restores/query mode on failure, and updates sysfs visibility on success. Ring assignment maps ring types to XCP IP blocks and instance masks, then scheduler-list update resets reference counts and builds per-XCP scheduler arrays. Scheduler selection assigns no-partition opens to the least-used XCP and returns schedulers for the requested hardware IP/priority.

Sysfs configuration initialization creates `compute_partition_config`, supported-mode files, optional NPS mode file, resource subdirectories, and per-resource `num_inst`/`num_shared` attributes. Per-XCP sysfs entries live under each DRM device and expose metrics when the XCP is valid.

## Dependencies
The file depends on AMDGPU XCP definitions, the partition DRM driver in `../amdxcp/amdgpu_xcp_drv.h`, DRM device registration, AMDGPU rings/schedulers, GFX instance masks, DPM XCP metrics, KFD init/fini, memory partition data from GMC, and sysfs/kobject APIs.

## Integration Points
XCP affects file open partition selection, VM memory partition id assignment, scheduler selection for command submission, ring isolation ids, KFD lifecycle during partition switching, partition DRM minors, per-partition metrics, and supported partition-mode reporting.

## Risks
Partition mode changes are hardware- and hook-dependent; failures leave code relying on query fallback or cached mode. Auxiliary DRM devices temporarily replace driver/minor/vma manager pointers and must restore them correctly on unplug. Scheduler arrays are indexed by ring type and priority, so unsupported ring types or missing masks cause `-ENOENT`. Sysfs cleanup has delicate kobject lifetime rules; the error path in resource creation appears to use `xcp_cfg->xcp_res[i]` inside a loop over `j`, which is worth scrutiny. Least-used XCP assignment mutates `fpriv->xcp_id` lazily and must align with memory partition ids.

## Test/Build Signals
Signals include successful manager init with valid hooks, partition DRM device allocation/registration, sysfs config and metrics visibility, supported mode strings matching XCC count, partition switch/query behavior, KFD reinit after switching, ring-to-XCP assignment logs, scheduler selection/reference counts, and clean unplug/sysfs fini without kobject warnings.
