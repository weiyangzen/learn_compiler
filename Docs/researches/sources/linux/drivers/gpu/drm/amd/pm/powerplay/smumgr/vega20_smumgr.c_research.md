# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.c

## Purpose
This file implements the legacy PowerPlay SMU manager for Vega20/SMU11 hardware. It provides low-level MP1 mailbox access, SMC RAM-running detection, SMU table allocation and transfer, feature control, activity-monitor coefficient transfer, PPTable address programming, I2C control setup, and the Vega20 SMU function vtable.

## Important APIs/Data Structures
- `vega20_smu_funcs` registers the implementation with generic PowerPlay.
- `vega20_is_smc_ram_running` checks MP1 firmware flags through PCIE MMIO.
- `vega20_send_msg_to_smc`, `vega20_send_msg_to_smc_with_parameter`, and `vega20_get_argument` implement mailbox access through MP1 C2PMSG registers.
- `vega20_copy_table_from_smc` and `vega20_copy_table_to_smc` handle generic table transfer.
- `vega20_set_activity_monitor_coeff`, `vega20_get_activity_monitor_coeff`, and `vega20_set_pptable_driver_address` are exported Vega20-specific helpers.

## Control Flow
Message send waits for a nonzero response, clears the response register, optionally writes a parameter, sends a message, then treats `PPSMC_Result_OK` as success. Initialization checks SMU firmware availability, allocates the backend, creates BOs for PPTable, watermarks, PM status log, OverDrive, SMU metrics, and activity monitor coefficients, then initializes SMU11 I2C control. Start validates SMC RAM is running and programs the tools address. Table operations program driver DRAM high/low address registers, issue transfer messages, and use HDP flush/invalidate around CPU-visible memory. Finalization tears down I2C control, frees each BO, and clears the backend.

## Dependencies
The file depends on Vega20 and SMU11 firmware interface headers, MP1 register definitions, AMDGPU BO allocation, HDP cache management, CGS firmware lookup, SMU7 firmware-type conversion, SMU11 I2C control helpers, and `pp_hwmgr` state.

## Integration Points
Generic PowerPlay uses `vega20_smu_funcs` for initialization, start, messaging, argument reads, DPM-running checks, and table management. Vega20 hwmgr code can use exported helpers for feature masks, activity monitor coefficients, and PPTable driver-address setup. Firmware communication occurs through MP1 C2PMSG registers and VRAM-backed shared tables.

## Risks
Mailbox waits depend on register response behavior and can fail with `-EIO` when firmware returns non-OK responses. Table ID and structure-size mismatch can corrupt firmware-visible data. The activity-monitor transfer packs workload type into the high bits of the table argument, so callers must supply valid workload IDs. I2C init failure unwinding shares the `err4` label and must preserve correct BO cleanup ordering.

## Test/Build Signals
Build coverage requires SMU11/Vega20 headers and `smu_v11_0_i2c`. Runtime signals include MP1 firmware interrupts-enabled flag set, successful mailbox messages, successful tools/PPTable address programming, table transfers for metrics and watermarks, activity-monitor set/get round trips, and `vega20_is_dpm_running` seeing `SMC_DPM_FEATURES`.
