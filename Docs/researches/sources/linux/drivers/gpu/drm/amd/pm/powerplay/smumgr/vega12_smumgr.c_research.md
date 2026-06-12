# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.c

## Purpose
This file implements the legacy PowerPlay SMU manager for Vega12 SMU9 hardware. It allocates firmware table buffers, transfers tables through SMU mailbox messages, controls 64-bit SMU feature masks, and registers the Vega12 SMU function table.

## Important APIs/Data Structures
- `vega12_smu_funcs` is the exported SMU manager vtable.
- `vega12_copy_table_from_smc` and `vega12_copy_table_to_smc` transfer tables using driver DRAM address messages and `TransferTable*` commands.
- `vega12_enable_smc_features` splits a 64-bit feature mask into low/high 32-bit mailbox commands.
- `vega12_get_enabled_smc_features` reconstructs the 64-bit enabled-feature mask from low/high SMC queries.
- `struct vega12_smumgr` stores table entries indexed by SMU firmware `TABLE_*` IDs.

## Control Flow
Initialization verifies SMU firmware presence, allocates the backend, and creates VRAM BOs for PPTable, watermarks, PM status log, AVFS fuse override, OverDrive, and SMU metrics tables. Each allocation records version and size; failures unwind previous BOs. `vega12_start_smu` asserts SMC RAM is running and then programs the PM status log tools address. Table-manager calls dispatch to copy-from or copy-to helpers based on `rw`. Finalization frees each table BO and clears the backend pointer.

## Dependencies
The implementation depends on `smu9_smumgr` message helpers, Vega12 PP-SMC message IDs, Vega12 SMU9 driver-interface table definitions, CGS firmware lookup, AMDGPU BO allocation, HDP cache management, PP debug assertions, and `pp_hwmgr`.

## Integration Points
The generic PowerPlay SMU layer invokes `vega12_smu_funcs`. Vega12 hwmgr code uses the feature helpers to manipulate SMC-controlled DPM features. The SMU firmware uses the programmed MC addresses to DMA table data between firmware and driver memory.

## Risks
The implementation assumes table IDs are valid `TABLE_COUNT` indices and that firmware table layouts match the compiled SMU9 headers. Unlike Vega10, table upload does not skip SR-IOV VFs in this file, so platform permission handling must be correct elsewhere. Several failures collapse to `-EINVAL`, and missing table version/size setup causes transfer-time assertions.

## Test/Build Signals
Build coverage should include Vega12 PowerPlay with `vega12/smu9_driver_if.h`. Runtime signals include successful allocation/free of all table BOs, successful start after `smu9_is_smc_ram_running`, low/high feature enable/disable mailbox success, and working PPTable, watermarks, OverDrive, and metrics table transfers.
