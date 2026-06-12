# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.c

## Purpose
This file implements the SMU manager for Vega10 SMU9 hardware in the legacy PowerPlay stack. It allocates driver-visible SMU tables in VRAM, transfers tables between driver memory and SMU firmware, manages SMU feature enablement, verifies the firmware interface, and registers Vega10 SMU callbacks.

## Important APIs/Data Structures
- `vega10_smu_funcs` exposes the SMU manager vtable.
- `struct vega10_smumgr` contains a `smu_table_array` with entries for PPTable, watermarks, AVFS, PM status log/tools, and AVFS fuse override.
- `vega10_copy_table_from_smc` and `vega10_copy_table_to_smc` implement mailbox-driven table transfers.
- `vega10_enable_smc_features` and `vega10_get_enabled_smc_features` provide feature control/status helpers used by the Vega10 hwmgr.

## Control Flow
`vega10_smu_init` first verifies SMU firmware availability through CGS, allocates the private backend, then creates kernel BOs for each supported SMU table. On failure it unwinds already-created BOs. `vega10_start_smu` checks that SMC RAM is running, verifies the driver interface version except for selected early Vega10 revisions, and programs the tools-table address. Table manager calls choose copy-from-SMC or copy-to-SMC based on the `rw` flag. Finalization frees all allocated BOs and clears `hwmgr->smu_backend`.

## Dependencies
The file depends on SMU9 mailbox helpers, Vega10 PP-SMC message IDs, SMU9 driver-interface table types, CGS firmware lookup, AMDGPU kernel BO allocation, HDP flush/invalidate, PCI device IDs, and generic `pp_hwmgr` state including `not_vf`.

## Integration Points
The generic PowerPlay layer calls through `vega10_smu_funcs`. Hwmgr code can call the exported feature helpers to enable, disable, or query SMC features. The SMU firmware reads/writes tables through VRAM addresses supplied with `PPSMC_MSG_SetDriverDramAddrHigh/Low` and transfer messages.

## Risks
The table ID guard is `MAX_SMU_TABLE`, while firmware table IDs are separately stored in each entry; incorrect mapping can transfer the wrong firmware table. SR-IOV VFs intentionally skip table uploads and feature changes, so VF behavior depends on VBIOS or hypervisor setup. Interface-version exceptions for specific device/revision IDs are fragile. Error unwinding returns `-EINVAL` for multiple allocation failures, losing exact error codes.

## Test/Build Signals
Build coverage requires the Vega10 PowerPlay path with SMU9 headers. Runtime signals include successful BO allocation for all configured tables, `vega10_verify_smc_interface` success, tools address programming, successful PPTable and watermark transfers, and `vega10_is_dpm_running` returning true when `SMC_DPM_FEATURES` are enabled.
