# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.h

## Purpose

This header defines the public and cross-variant interface for the SMU 13.0.6 PPT implementation. It exposes the setup hook, private capability enum, driver PPTable shape, metrics class declarations, and helper prototypes used by the 13.0.6 C implementation and by the related 13.0.12 support code.

It also defines software metrics field lists for the L2 SWSMU code layer, allowing generated metrics classes to represent full-GPU and partition/XCP metrics in a structured way.

## Important APIs and Data Structures

- `smu_v13_0_6_set_ppt_funcs(struct smu_context *smu)`: installs the 13.0.6-family PPT backend into `struct smu_context`.
- UMD p-state constants:
  - `SMU_13_0_6_UMD_PSTATE_GFXCLK_LEVEL`
  - `SMU_13_0_6_UMD_PSTATE_SOCCLK_LEVEL`
  - `SMU_13_0_6_UMD_PSTATE_MCLK_LEVEL`
- `enum METRICS_LIST_e`: names metrics table version selectors `METRICS_VERSION_V0`, `METRICS_VERSION_V1`, and `METRICS_VERSION_V2`.
- `struct PPTable_t`: compact driver-side table storing power limits, max/min GFXCLK, fixed-size frequency tables for FCLK/UCLK/SOCCLK/VCLK/DCLK/LCLK, max/min LCLK DPM range, AID serial number, node and fast PPT limits, and an initialization flag.
- `enum smu_v13_0_6_caps`: private capability bits for DPM, DPM policy, alternate metrics, UCLK max setting, PCIe metrics, MCA debug, per-instance metrics, CTF limits, RMA message, ACA syndrome decoding, SDMA/VCN resets, static metrics, host-limit metrics, board voltage, PLDM version, temperature/NPM/system power metrics, RAS EEPROM, fast PPT, and AID/XCD/HBM temperature metrics.
- Size macros such as `SMU_13_0_6_NUM_XGMI_LINKS`, `SMU_13_0_6_MAX_GFX_CLKS`, `SMU_13_0_6_MAX_CLKS`, `SMU_13_0_6_MAX_XCC`, `SMU_13_0_6_MAX_VCN`, `SMU_13_0_6_MAX_JPEG`, `SMU_13_0_6_MAX_AID`, and `SMU_13_0_6_MAX_HBM_STACKS`.
- Public 13.0.6 helpers:
  - `smu_v13_0_6_cap_supported`
  - `smu_v13_0_6_get_static_metrics_table`
  - `smu_v13_0_6_get_metrics_table`
- Public 13.0.12 helper prototypes used by this family path, including DPM-running query, metrics sizes, driver PPTable setup, metric reads, XCP metrics, table lifecycle, NPM/system-power sensors, maps, temperature funcs, and RAS driver.
- `SMU_13_0_6_METRICS_FIELDS`: macro list for generated full GPU metrics class fields, including temperatures, power, activity, bandwidth, energy, accumulators, throttler residencies, PCIe and XGMI metrics, clocks, JPEG/VCN/GFX busy arrays, host-limit accumulators, and per-AID/XCD/HBM temperatures.
- `SMU_13_0_6_PARTITION_METRICS_FIELDS`: macro list for generated partition metrics fields, focused on per-partition clocks, busy values, host-limit accumulators, accumulation counter, and firmware timestamp.
- Generated classes:
  - `struct smu_v13_0_6_gpu_metrics`
  - `struct smu_v13_0_6_partition_metrics`

## Control Flow

The header itself has no executable control flow, but it defines contracts used by the C implementation:

- ASIC setup code calls `smu_v13_0_6_set_ppt_funcs()`, after which the common SMU framework dispatches through the installed function table.
- The C implementation stores private caps in the DPM context and tests them through `smu_v13_0_6_cap_supported()`.
- Driver PPT setup fills `struct PPTable_t` once and later DPM, power-limit, unique-ID, and fast-PPT paths consume it.
- Metrics retrieval uses `smu_v13_0_6_get_metrics_table()` for dynamic tables and `smu_v13_0_6_get_static_metrics_table()` for static values, with 13.0.12 helper hooks available for variant-specific handling.
- The metrics field macros are expanded only when `SWSMU_CODE_LAYER_L2` is defined. In that mode the header includes `smu_cmn.h`, declares generated metrics classes, and exposes `smu_v13_0_12_get_gpu_metrics()` for variant-specific filling.

## Dependencies

- Consumers need `struct smu_context`, `MetricsMember_t`, `enum amd_pp_sensors`, `struct amdgpu_xcp`, mapping structures, temperature functions, and RAS driver types declared by surrounding AMDGPU/SMU headers.
- Under `SWSMU_CODE_LAYER_L2`, the header directly includes `smu_cmn.h` to use `DECLARE_SMU_METRICS_CLASS` and SMU metrics macro helpers such as `SMU_MATTR`, `SMU_MUNIT`, and `SMU_MTYPE`.
- The structure and helper prototypes depend on firmware metric table definitions supplied elsewhere by the SMU 13.0.6/13.0.12 driver-interface headers.

## Integration Points

- Included by `smu_v13_0_6_ppt.c` as its local interface and metrics-class definition source.
- Used by any SMU ASIC selection code that needs to bind the SMU 13.0.6-family backend.
- Provides declarations for 13.0.12 functions and maps that are selected by the 13.0.6 C implementation when MP1 IP version is 13.0.12.
- The generated metrics classes are consumed by GPU metrics and XCP partition metrics paths, and therefore form part of the user-visible metrics ABI inside the driver.
- `struct PPTable_t` bridges firmware metrics/static metrics to DPM table setup, power-limit handling, UID setup, and unique-ID reporting.

## Risks

- `struct PPTable_t` uses fixed four-entry clock tables. If firmware exposes more levels than these arrays represent, users of this structure can truncate or misrepresent DPM state.
- Capability enum ordering is part of the bit layout used with `BIT_ULL(cap)`. Reordering values would change persisted runtime meaning inside `dpm_context->caps`.
- Metrics field macro dimensions must match firmware and hardware limits. Wrong constants for XGMI links, XCCs, VCN/JPEG instances, AIDs, or HBM stacks can corrupt metrics interpretation or omit data.
- The header mixes default 13.0.6 declarations with 13.0.12 declarations. Callers must still gate variant-specific functions by IP version and capabilities.
- Standalone inclusion can fail if prerequisite AMDGPU/SMU types are not declared before the header, especially outside the normal SWSMU include order.

## Test/Build Signals

- Compile signals include successful expansion of `DECLARE_SMU_METRICS_CLASS` when `SWSMU_CODE_LAYER_L2` is set and successful resolution of all 13.0.12 extern declarations at link time.
- Runtime setup should confirm `smu_v13_0_6_set_ppt_funcs()` installs maps and function tables and that capability checks reflect firmware-version initialization.
- Metrics tests should validate the generated `smu_v13_0_6_gpu_metrics` and `smu_v13_0_6_partition_metrics` sizes and fields against consumers of `get_gpu_metrics` and `get_xcp_metrics`.
- DPM/power tests should confirm that values stored in `struct PPTable_t` correctly drive clock tables, unique IDs, board voltage, and fast PPT limits.
