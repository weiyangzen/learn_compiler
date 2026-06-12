# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.h

## Purpose

This header declares the common swSMU helper API implemented by `smu_cmn.c` and provides reusable macros for GPU metrics structure generation. It is the shared interface between chip-specific PPT code and the common SMU transport, feature, table, metrics, DPM, and policy helpers.

## Important APIs/Data Structures

- Declares `smu_msg_v1_ops`, `smu_msg_wait_response()`, and `smu_msg_send_async_locked()` for the common SMU message backend.
- Declares SMU message wrappers such as `smu_cmn_send_smc_msg_with_param()`, `smu_cmn_send_smc_msg()`, `smu_cmn_send_debug_smc_msg_with_param()`, and `smu_cmn_wait_for_response()`.
- Declares feature and mask helpers including `smu_cmn_feature_is_supported()`, `smu_cmn_feature_is_enabled()`, `smu_cmn_clk_dpm_is_enabled()`, `smu_cmn_get_enabled_mask()`, `smu_cmn_feature_set_enabled()`, and `smu_cmn_set_pp_feature_mask()`.
- Declares table, firmware, and metrics helpers including `smu_cmn_get_smc_version()`, `smu_cmn_check_fw_version()`, `smu_cmn_update_table_read_arg()`, `smu_cmn_write_pptable()`, `smu_cmn_get_metrics_table()`, and `smu_cmn_get_combo_pptable()`.
- Provides `smu_cmn_init_soft_gpu_metrics()`, `smu_cmn_init_partition_metrics()`, `smu_cmn_init_baseboard_temp_metrics()`, and `smu_cmn_init_gpuboard_temp_metrics()` initialization macros.
- Provides `DECLARE_SMU_METRICS_CLASS()` and related `SMU_METRICS_SCALAR`/`SMU_METRICS_ARRAY` macros for turning chip-specific field lists into typed C structures and descriptor initialization.

## Control Flow

- Callers include this header, map generic SMU IDs through the declared helpers, and use common table/message operations from chip-specific callback implementations.
- Metrics flow is compile-time macro expansion: a chip field-list macro is passed to `DECLARE_SMU_METRICS_CLASS()` to create a struct and initializer for metrics descriptors.
- PCIe speed/width helpers provide stable conversions for DPM reporting paths.

## Dependencies

- Depends on swSMU core types such as `struct smu_context`, `struct smu_msg_ctl`, `struct smu_dpm_context`, `struct smu_dpm_policy`, and metrics descriptor types.
- Depends on AMDGPU metrics enum names via the `AMDGPU_METRICS_ATTR_ID_*`, `AMDGPU_METRICS_TYPE_*`, and `AMDGPU_METRICS_UNIT_*` macros.
- Exposes SMU interrupt context IDs used by interrupt-handling code outside this file.

## Integration Points

- Included by chip-specific SMU PPT implementations across SMU 11, 12, 13, 14, and 15 families.
- The metrics macro layer integrates chip telemetry schemas with common PM metrics reporting.
- Message and feature declarations provide the stable surface used by `amdgpu_smu.c` and PPT callbacks to communicate with firmware.

## Risks

- Macro-generated metrics structures are sensitive to type names, field order, and array sizes; compile success does not guarantee firmware schema correctness.
- Default return values in common helper wrappers influence callers' fallback behavior, especially where unsupported operations are expected.
- The header exposes broad shared APIs, so incompatible signature changes can break many PPT implementations at once.

## Test/Build Signals

- Build signal: all swSMU PPT files compile after including this header and expanding metrics classes.
- Runtime signal: DPM, metrics, table, and feature paths work across multiple ASIC families using the common helpers.
- Regression signal: macro expansion errors, missing metrics attributes, or unsupported-operation regressions indicate a mismatch between this header and chip-specific code.
