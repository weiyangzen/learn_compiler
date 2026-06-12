# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.c

## Purpose
`amdgpu_xgmi.c` implements XGMI hive management, topology synchronization, sysfs exposure, peer bandwidth/hops queries, link status, reset-on-init coordination, NPS-change requests, and XGMI/WAFL RAS handling. It turns firmware-provided XGMI node and hive identifiers into a kernel-managed multi-GPU hive and supplies error-count/reset/injection support for multiple hardware generations.

## Important APIs/Data Structures
Public APIs include `amdgpu_xgmi_add_device()`, `amdgpu_xgmi_remove_device()`, `amdgpu_get_xgmi_hive()`, `amdgpu_put_xgmi_hive()`, `amdgpu_xgmi_update_topology()`, `amdgpu_xgmi_set_pstate()`, `amdgpu_xgmi_get_hops_count()`, `amdgpu_xgmi_get_bandwidth()`, `amdgpu_xgmi_get_is_sharing_enabled()`, `amdgpu_get_xgmi_link_status()`, `amdgpu_xgmi_ras_sw_init()`, `amdgpu_xgmi_reset_on_init()`, `amdgpu_xgmi_request_nps_change()`, `amdgpu_xgmi_same_hive()`, and `amdgpu_xgmi_early_init()`. Global state is guarded by `xgmi_mutex` and held in `xgmi_hive_list`. RAS support uses PCS field tables, per-ASIC error-status register arrays, ACA bank ops for XGMI 6.4.x, `xgmi_ras_hw_ops`, and exported `struct amdgpu_xgmi_ras xgmi_ras`.

## Control Flow
Device add begins by initializing PSP XGMI state, reading hive/node IDs, obtaining or creating a hive, adding the device to the hive list, updating PSP topology on all hive devices, optionally fetching extended topology data, and creating device/hive sysfs links. Device removal reverses sysfs, task-barrier, list, kobject, and global-list state. Link status reads IP-specific SMN state and maps disabled/LS0/other states to link results. RAS late init resets counts, registers the block, and binds ACA for v6.4.x. Error query/reset paths either use legacy PCS registers or v6.4.x MCA/ACA registers. Reset-on-init schedules hive-wide reset work once all expected nodes are present.

## Dependencies
The file depends on AMDGPU core, PSP XGMI commands, reset domains, RAS infrastructure, ACA/MCA helpers, SMUIO socket/die info, DPM/PM policy helpers, DF FICA access, SOC15/SMN register access, sysfs/kobject APIs, task barriers, and generated XGMI/WAFL register masks. It also uses SR-IOV checks to alter initialization and sharing behavior.

## Integration Points
GMC stores per-device XGMI state and calls these functions during initialization and teardown. PSP code provides hive ID, node ID, and topology. Sysfs exposes `xgmi_device_id`, `xgmi_physical_id`, `xgmi_error`, hops, links, and optional port numbers. RAS registers XGMI/WAFL as `AMDGPU_RAS_BLOCK__XGMI_WAFL`. Reset code uses hive reset domains and reset-on-init work. Memory-management and peer-to-peer paths use same-hive, relative physical address, hops, bandwidth, and sharing helpers.

## Risks
Hive lifetime depends on kobject references plus global and per-hive locks; incorrect reference release or list removal can leak or use freed hive state. `amdgpu_xgmi_set_pstate()` contains an early return that disables the later pstate switching logic, so its apparent code path is mostly inactive. Topology update failures during add can leave partially added devices that need careful unwinding. Error decoding is hardware-generation-specific and hard-coded register arrays can become stale. Several functions return zero on unsupported or missing XGMI, so callers must distinguish "not supported" from "success with no data" where needed.

## Test/Build Signals
Build coverage requires generated register headers, RAS/ACA/reset/PSP interfaces, and sysfs symbols. Runtime signals include successful hive sysfs creation, correct node counts across multi-GPU hives, PSP topology updates without errors, expected link-status results on XGMI 6.4.x, accurate bandwidth/hops reporting, RAS block registration and error count reset/query, successful reset-on-init scheduling only when all nodes are present, and clean hive deletion after the last device removal.
