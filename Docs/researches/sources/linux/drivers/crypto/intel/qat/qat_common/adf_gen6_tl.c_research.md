# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_tl.c

## Purpose
Defines the GEN6 telemetry layout, counter descriptors, and per-slice/per-ring-pair metadata used by the generic telemetry and debugfs layers.

## Important APIs/Data Structures
Exports `adf_gen6_init_tl_data`; internally defines `dev_counters`, `sl_util_counters`, `sl_exec_counters`, `cmdq_counters`, and `rp_counters` arrays using `ADF_TL_COUNTER` macros.

## Control Flow
Static tables map MMIO layout offsets to logical telemetry counters. `adf_gen6_init_tl_data` fills an `adf_tl_hw_data` structure with layout sizes, conversion factors, counter arrays, queue multipliers, and ring-pair limits.

## Dependencies
Depends on `adf_gen6_tl.h` for layout structs/constants, `adf_telemetry.h` and `adf_tl_debugfs.h` for shared telemetry types, and firmware slice-count definitions from `icp_qat_fw_init_admin.h`.

## Integration Points
Consumed by device-specific init code before generic telemetry startup. The generic telemetry engine later uses the populated `adf_tl_hw_data` to DMA snapshots and format debugfs output.

## Risks
Counter offset tables must exactly match hardware layout. Mistakes here surface as incorrect telemetry values rather than hard failures, which makes regressions difficult to detect without hardware validation.

## Test/Build Signals
Static assertions ensure all command-queue counter arrays have matching sizes. Build success and meaningful telemetry debugfs output are the main validation signals.
