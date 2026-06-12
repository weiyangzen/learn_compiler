# Research: sources/linux/tools/power/x86/intel-speed-select/isst-core-tpmi.c

## Purpose

`isst-core-tpmi.c` implements the Intel Speed Select platform backend for TPMI-based API versions 2 and 3. It maps common Speed Select operations onto structured ioctls for TPMI performance levels, base frequency, turbo frequency, core-power/CLOS, CLOS associations, punit validation, feature toggles, and uncore adjustments.

## Important APIs and Data Structures

- `tpmi_get_platform_ops()` returns the static `tpmi_ops` table.
- `tpmi_process_ioctl()` centralizes opening `/dev/isst_interface`, issuing the ioctl, debug-printing the ioctl name, and returning success/failure.
- TPMI ioctl payloads include `struct isst_tpmi_instance_count`, `struct isst_core_power`, `struct isst_perf_level_info`, `struct isst_perf_level_data_info`, `struct isst_perf_level_cpu_mask`, `struct isst_base_freq_info`, `struct isst_turbo_freq_info`, `struct isst_perf_feature_control`, `struct isst_clos_param`, and `struct isst_if_clos_assoc_cmds`.
- Shared output structures from `isst.h` are populated with MHz values directly; `tpmi_get_disp_freq_multiplier()` therefore returns `1`.
- `FEATURE_ENABLE_WAIT_US` and `FEATURE_ENABLE_RETRIES` define polling after feature state writes.

## Control Flow

`isst-core.c` selects this backend for API versions 2 and 3. Each callback fills an ioctl struct with socket and power-domain IDs from `struct isst_id`, calls `tpmi_process_ioctl()`, and translates returned fields into the common structures.

Important flows:

- `tpmi_is_punit_valid()` checks `ISST_IF_COUNT_TPMI_INSTANCES` and tests the valid punit mask.
- `tpmi_get_config_levels()` reads feature revision, max level, current level, lock, and enabled state.
- `tpmi_get_ctdp_control()` validates level masks, decodes per-level support for API version greater than 2, and adds core-power support/state.
- `tpmi_get_tdp_info()` reads performance-level power, base frequencies, TjMax, memory frequency, cooling type, and fabric frequencies; it optionally reads a second fabric domain.
- `tpmi_get_get_trls()` copies bounded TRL frequency tables from the kernel into `ctdp_level->trl_ratios`.
- `tpmi_get_trl_bucket_info()` encodes bucket core counts into the shared `unsigned long long` bucket field.
- `tpmi_set_pbf_fact_status()` writes a combined feature bitmap and polls until the selected feature reaches the requested state.
- `tpmi_pm_qos_config()` and `tpmi_set_clos()` fan out package-scoped changes across valid punit domains, restoring the caller's original punit afterward.

## Dependencies

This file depends on the TPMI-capable `isst_if` ioctl ABI exposed through `/dev/isst_interface`, shared helpers from `isst-config.c` for platform API version, punit validation, topology mapping, and debug state, plus sysfs uncore frequency files under `/sys/devices/system/cpu/intel_uncore_frequency/`.

## Integration Points

The TPMI backend is hidden behind the common `struct isst_platform_ops` interface. Command handlers in `isst-config.c` and shared processing in `isst-core.c` use the same `isst_*` wrappers for mailbox and TPMI, while this file provides TPMI-specific value units, level names, and ioctl translations.

## Risks

- `tpmi_process_ioctl()` opens the device for every operation, which is simple but can be expensive during large topology scans.
- Level support is interpreted differently for API version 3 versus earlier versions; mismatches can make valid levels appear unsupported.
- `tpmi_get_get_trl()` ignores the requested TRL level and returns level 0 data, as noted by the local FIXME.
- Package-scoped CLOS operations temporarily mutate `id->punit`; failures must restore it correctly.
- `_set_uncore_min_max()` scans sysfs entries and may silently return if attributes are missing or formatted unexpectedly.
- Feature enable polling uses fixed retry counts and may fail on slow hardware state propagation.

## Test and Build Signals

Build signals include compatibility with the active `<linux/isst_if.h>` ioctl structs and constants. Runtime validation needs TPMI-capable hardware and driver support. Strong smoke tests are platform info with API version 2/3, perf-profile level dumps, level set plus reread, base-freq/turbo-freq enable polling, CLOS config across domains, and debug output showing expected TPMI ioctl names.
