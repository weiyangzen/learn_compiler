# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/amdgpu_smu.h

## Purpose

`amdgpu_smu.h` is the central public/private contract for AMDGPU SWSMU. It defines common SMU state, power/DPM/table/cache structures, backend callback interfaces, firmware messaging control structures, feature-bit helpers, exported SWSMU entry points, and common macros used by the ASIC-specific PM implementations.

The header separates generic driver state from ASIC-specific implementation by placing common state in `struct smu_context` and hardware-specific behavior in `struct pptable_funcs`, mapping tables, and message control blocks.

## Important APIs and Data Structures

- `struct smu_context` is the top-level SWSMU object. It stores the `amdgpu_device`, callback tables, SMU table context, DPM context, power-gate context, temperature context, BACO state, thermal range, feature capability bitmap, power limits, pptable pointers, watermark state, workload state, firmware versions, work items, fan state, user DPM profile, STB context, WBRF state, and `smu_msg_ctl`.
- `struct pptable_funcs` is the primary ASIC backend interface. It includes firmware/table setup, feature control, DPM clocks, overdrive, fan control, thermal handling, display integration, power gates, BACO/reset, metrics, RAS, WBRF, STB, I2C, and PM policy operations.
- `struct smu_table_context`, `struct smu_table`, `struct smu_table_cache`, `struct smu_driver_table`, and `enum smu_table_id` model SMU-transferable tables, cached driver-side metrics, BO-backed driver tables, memory pools, and specific logical table IDs.
- `struct smu_msg_config`, `struct smu_msg_args`, `struct smu_msg_ops`, and `struct smu_msg_ctl` model the common SMU messaging layer: registers, arguments, output arguments, flags, timeouts, locks, message maps, and protocol operations.
- `struct smu_feature_bits`, `struct smu_feature`, `enum smu_feature_list`, and the inline bitmap helpers manage supported and allowed feature masks up to `SMU_FEATURE_MAX`.
- `struct smu_user_dpm_profile` records user-restorable fan, power-limit, overdrive, and manual clock settings.

## Control Flow

The header enables a layered flow. Common code allocates a `smu_context`, then the selected backend fills `ppt_funcs` and mapping tables. Common lifecycle functions call backend operations through `pptable_funcs`, and shared helpers maintain caches, feature masks, DPM policy state, and exported AMDGPU interfaces.

Table operations use initialization helpers to allocate caches and driver buffers, validate cache freshness with jiffies-based intervals, and return cached metric or temp-table buffers when valid. Feature helpers initialize the supported and allowed lists, reject bits beyond `feature_num`, and convert bitmaps to and from 32-bit arrays for firmware-facing masks.

Message operations are abstracted behind `smu_msg_ctl`: callers supply a common `enum smu_message_type`, arguments, flags such as async or lock-held, and timeout, while IP-level ops handle actual register protocol and response decoding.

## Dependencies

The header depends on Linux kernel primitives such as bitmaps, mutexes, work structs, firmware objects, ACPI WBRF types, and units. It includes AMDGPU core headers and PM/display interfaces including `amdgpu.h`, `kgd_pp_interface.h`, `dm_pp_interface.h`, `dm_pp_smu.h`, `smu_types.h`, and firmware declarations.

Many enum and struct fields are defined by surrounding AMDGPU PM interfaces, including PP clock types, power profiles, policy IDs, sensors, RAS SMU driver types, XCP metrics, display clock tables, and watermarks.

## Integration Points

- `amdgpu_smu.c` implements the lifecycle functions and many exported prototypes declared here.
- ASIC-specific backends include this header to populate `pptable_funcs`, mapping arrays built with `MSG_MAP`, `CLK_MAP`, `FEA_MAP`, `TAB_MAP`, `PWR_MAP`, and `WORKLOAD_MAP`, and table sizes initialized with `SMU_TABLE_INIT`.
- SMU firmware interface headers provide the ASIC-specific table IDs, feature bits, message IDs, metrics layouts, and PP table layouts consumed by backend implementations.
- Display, sysfs, RAS, reset, debugfs, and PM policy code interact with the exported functions declared in the non-layered section.

## Risks

`struct pptable_funcs` is broad and optional-by-pointer; common code must check callbacks before use, and backend authors must understand which callbacks are required for their ASIC. `struct smu_context` is shared across lifecycle, interrupt, workqueue, sysfs, and reset paths, so field ownership and locking assumptions are critical.

Firmware-facing structs and maps must stay ABI-compatible with the selected PMFW. Feature bit helpers guard against out-of-range bit numbers, but incorrect `feature_num` or mapping tables can silently hide features. Cache helpers rely on correct interval and size initialization; a zero interval intentionally invalidates the cache.

## Test and Build Signals

Compile signals include all SWSMU backends building against this callback contract and no missing prototypes for exported helpers. Runtime signals include successful table cache allocation/free, feature-mask reads, metrics cache reuse, PM policy sysfs output, WBRF handling, reset capability checks, and no invalid feature-list warnings from `__smu_feature_get_list()`.
