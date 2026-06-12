# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_shared_types.h

## Purpose
`dml2_core_shared_types.h` defines the internal data model for DML2 core calculations. It centralizes IP capabilities, per-pipe derived state, mode-support outputs, mode-programming outputs, calculator parameter bundles, scratch storage, and the internal display mode library container.

## Important APIs/Data Structures
- `struct dml2_core_ip_params` stores hardware limits and feature flags for clocks, buffers, DSC, DCC, MALL/SVP, MRQ, cursor, writeback, and host VM behavior.
- `struct dml2_core_internal_DmlPipe` is the per-plane/per-pipe normalized input used by calculation routines.
- Enums define internal request size, bandwidth type, SoC state type, output type, and output rate.
- `struct dml2_core_internal_mode_support_info`, `struct dml2_core_internal_mode_support`, and `struct dml2_core_internal_mode_program` hold support reasons, calculated clocks, bandwidths, watermarks, buffer sizes, p-state support, DLG/RQ programming intermediates, mcache settings, and final per-plane/per-stream decisions.
- Parameter bundles such as `dml2_core_calcs_mode_support_ex`, `dml2_core_calcs_mode_programming_ex`, `CalculatePrefetchSchedule_params`, `CalculateVMRowAndSwath_params`, and `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport_params` provide structured inputs/outputs for large calculator functions.
- `struct dml2_core_internal_scratch` aggregates local and parameter storage to avoid large stack allocations.
- `struct dml2_core_internal_display_mode_lib` owns IP/SOC data plus mode support, mode programming, overridable shared calculation callbacks, and scratch memory.

## Control Flow
The header itself has no executable control flow, but its structures define the data flow of the core pipeline: top-level display config and min clock table enter mode support/programming bundles; calculations populate `ms` and `mp`; later register/programming extraction reads those fields.

## Dependencies
It includes `dml2_external_lib_deps.h`, `dml_top_display_cfg_types.h`, and `dml_top_types.h`. It depends heavily on DML2 max-size constants, display config structures, p-state enums, clock/QoS types, and hardware capability definitions.

## Integration Points
This is the shared contract between `dml2_core_dcn4_calcs`, core factories, core utilities, DPMM clock/watermark mapping, PMO optimization inputs, and MCG clock table consumers. Any consumer of `struct dml2_core_internal_display_mode_lib` is coupled to this header.

## Risks
- The header is very large and uses many parallel arrays indexed by planes, streams, pipes, SoC states, and bandwidth types; off-by-one or index-domain confusion is a major risk.
- Several fields appear duplicated, increasing maintenance risk and potential compiler or merge conflicts.
- Large scratch structures reduce stack pressure but make initialization discipline important; stale data can propagate if callers do not zero or overwrite fields consistently.
- ABI churn in this header has broad blast radius because it is included by core calculators and utility helpers.

## Test/Build Signals
Compile coverage is broad because most DML2 core files include this header directly or indirectly. Runtime signals include successful mode support/programming, coherent support reason flags, valid watermarks, and no array-bound issues across max plane/stream/pipe configurations.
