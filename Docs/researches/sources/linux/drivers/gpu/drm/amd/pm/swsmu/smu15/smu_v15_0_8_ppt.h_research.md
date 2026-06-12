# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.h

## Purpose

This header declares the SMU 15.0.8 power-play table interface and describes the metrics layouts consumed by the matching `smu_v15_0_8_ppt.c` implementation. It is a chip-specific contract layer: the rest of swSMU can install SMU 15.0.8 callbacks through `smu_v15_0_8_set_ppt_funcs()` and interpret telemetry using the field lists defined here.

## Important APIs/Data Structures

- `smu_v15_0_8_set_ppt_funcs(struct smu_context *smu)` is the only exported function in this header and is the integration hook used to attach the SMU 15.0.8 PPT operation table.
- Capability constants such as `SMU_15_0_8_NUM_XGMI_LINKS`, `SMU_15_0_8_MAX_XCC`, `SMU_15_0_8_MAX_VCN`, `SMU_15_0_8_MAX_JPEG`, `SMU_15_0_8_MAX_AID`, `SMU_15_0_8_MAX_MID`, and `SMU_15_0_8_MAX_HBM_STACKS` size telemetry arrays.
- `SMU_15_0_8_METRICS_FIELDS(SMU_SCALAR, SMU_ARRAY)` is an X-macro list for GPU metrics including temperatures, voltages, power, energy, activity, clocks, fan information, throttling status, XGMI data, PCIe counters, VCN/JPEG clocks, and HBM temperature arrays.
- `SMU_15_0_8_GPUBOARD_TEMP_METRICS_FIELDS()` and `SMU_15_0_8_BASEBOARD_TEMP_METRICS_FIELDS()` define board-level temperature sensor payloads.
- The field lists are intended to be consumed by the generic SMU metrics declaration macros in `smu_cmn.h`.

## Control Flow

- There is no runtime logic in this header. Compile-time consumers include it, expand the X-macros into typed metrics structs or initialization tables, and call `smu_v15_0_8_set_ppt_funcs()` during SMU chip setup.
- The effective control flow is data driven: common metrics helpers instantiate layouts from the macros, while the chip-specific PPT implementation fills and reports those fields.

## Dependencies

- Depends on `struct smu_context` from the swSMU context headers and on the metrics macro conventions declared in `smu_cmn.h`.
- Uses AMDGPU metrics attribute, unit, and type identifiers indirectly through `SMU_METRICS_SCALAR` and `SMU_METRICS_ARRAY` consumers.
- The dimensional constants must match firmware table sizes used by SMU 15.0.8 firmware and the corresponding `.c` implementation.

## Integration Points

- Integrated by the SMU 15 makefile and chip dispatch path that selects SMU 15.0.8 PPT functions for matching hardware.
- The metrics field lists feed user-visible telemetry paths that expose GPU metrics through AMDGPU PM interfaces.
- XGMI, HBM, PCIe, fan, and temperature fields connect this chip-specific telemetry schema to common swSMU formatting and reporting helpers.

## Risks

- Any mismatch between array dimensions and firmware-provided table dimensions can corrupt metrics interpretation or truncate data.
- X-macro changes affect all generated metrics structures at compile time, so field ordering and type/unit IDs must stay synchronized with firmware and userspace expectations.
- The header has no local validation; errors surface later as wrong telemetry, compile failures in macro expansion, or broken chip initialization.

## Test/Build Signals

- Build signal: `smu_v15_0_8_ppt.c` and any metrics class declarations using these macros compile without field/type mismatches.
- Runtime signal: SMU 15.0.8 devices successfully call `smu_v15_0_8_set_ppt_funcs()` and expose coherent metrics for clocks, power, thermals, XGMI, and HBM stacks.
- Regression signal: impossible sensor values, missing metrics fields, or array-bound warnings indicate a schema mismatch with firmware or common metrics macros.
