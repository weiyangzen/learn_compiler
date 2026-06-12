# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.c

## Purpose

This file implements common swSMU helper logic shared by chip-specific PPT implementations. It centralizes SMU message transport, response decoding, feature mask operations, firmware/table transfers, metrics table access, policy descriptions, DPM display formatting, PCIe index helpers, and firmware version checks.

## Important APIs/Data Structures

- `smu_msg_v1_ops` implements the version-1 SMU message operations used by `struct smu_msg_ctl`.
- Message entry points include `smu_cmn_send_smc_msg_with_param()`, `smu_cmn_send_smc_msg()`, `smu_cmn_send_debug_smc_msg()`, `smu_cmn_send_debug_smc_msg_with_param()`, `smu_cmn_wait_for_response()`, `smu_msg_wait_response()`, and `smu_msg_send_async_locked()`.
- Feature helpers include `smu_cmn_feature_is_supported()`, `smu_cmn_feature_is_enabled()`, `smu_cmn_get_enabled_mask()`, `smu_cmn_feature_update_enable_state()`, `smu_cmn_feature_set_enabled()`, `smu_cmn_set_pp_feature_mask()`, and `smu_cmn_disable_all_features_with_exception()`.
- Table and firmware helpers include `smu_cmn_get_smc_version()`, `smu_cmn_check_fw_version()`, `smu_cmn_update_table_read_arg()`, `smu_cmn_vram_cpy()`, `smu_cmn_write_watermarks_table()`, `smu_cmn_write_pptable()`, `smu_cmn_get_metrics_table()`, and `smu_cmn_get_combo_pptable()`.
- Formatting and policy helpers include `smu_cmn_print_dpm_clk_levels()`, `smu_cmn_print_pcie_levels()`, `smu_cmn_generic_soc_policy_desc()`, `smu_cmn_generic_plpd_policy_desc()`, and `smu_cmn_get_backend_workload_mask()`.
- `link_speed[]`, `__smu_message_names[]`, and `__smu_feature_names[]` provide common lookup/diagnostic mappings.

## Control Flow

- Message sends translate a generic `enum smu_message_type` into an ASIC-specific index with `smu_cmn_to_asic_specific_index()`, write parameter/message registers through message ops, wait or poll for response, decode the firmware response, optionally read output arguments, and rate-limit error printing.
- Feature operations query enabled feature masks from firmware, map generic feature IDs to ASIC indices, modify masks, and issue enable/disable messages where needed.
- Table operations select a SMU table, use firmware message protocols to transfer data between driver memory and SMU memory, and cache tables such as metrics or combo PPT data.
- Display-format helpers iterate DPM tables and mark current/custom levels for sysfs-like output buffers.
- Firmware version checking reads SMU interface versions, compares against driver expectations, and logs compatibility information.

## Dependencies

- Relies on `struct smu_context`, `struct smu_table_context`, `struct smu_feature`, `struct smu_dpm_context`, `struct smu_msg_ctl`, and chip-specific `ppt_funcs` mappings.
- Uses AMDGPU device state, register/message backends, kernel ratelimit utilities, mutexes, bitmaps, memory copy helpers, and `drm`/AMDGPU logging.
- Depends on firmware-defined SMU message IDs, table IDs, feature IDs, and response codes.

## Integration Points

- Chip-specific PPT files call these helpers instead of duplicating message and feature transport logic.
- `amdgpu_smu.c` and higher PM code reach these helpers through PPT callbacks and common swSMU APIs.
- Metrics and DPM outputs integrate with AMDGPU PM sysfs/debug interfaces.
- RAS-specific filtering in the message path interacts with SMU RAS driver hooks when RAS messages need special handling.

## Risks

- Message transport is firmware-sensitive: incorrect index mapping, timeout values, or response decoding can turn recoverable firmware errors into driver failures.
- Feature mask helpers assume bitmap sizes and ASIC-specific indices are valid; bad mappings can enable or disable the wrong SMU feature.
- Table transfer helpers operate on shared driver/firmware buffers, so size and direction mistakes can corrupt cached telemetry or PPT state.
- Error paths often return firmware/driver status codes while also logging; callers must distinguish transport success from command success.

## Test/Build Signals

- Build signal: all swSMU chip implementations compile against the exported helper prototypes in `smu_cmn.h`.
- Runtime signal: SMU commands complete without timeout, feature masks read back consistently, DPM levels print correctly, and metrics tables update successfully.
- Failure signal: repeated SMU response timeouts, `SMU_RESP_CMD_UNKNOWN`, firmware version warnings, or impossible DPM/PCIe levels usually indicate mapping or protocol drift.
