# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_auto.h

## Purpose
This header declares the four public DCN auto-calculation phases implemented in `dcn_calc_auto.c`.

## Important APIs/data structures
- `scaler_settings_calculation()` computes scaler ratios and taps.
- `mode_support_and_system_configuration()` checks mode support and chooses system/voltage configuration data.
- `display_pipe_configuration()` derives final pipe, DPP, swath, and buffer configuration.
- `dispclkdppclkdcfclk_deep_sleep_prefetch_parameters_watermarks_and_performance_calculation()` computes clocks, deep sleep, prefetch, watermarks, and performance values.
- All functions operate on `struct dcn_bw_internal_vars *`.

## Control flow
The header does not implement flow, but the declarations imply a staged calculation pipeline over a shared mutable bandwidth-model state object.

## Dependencies
It includes `dc.h` and `dcn_calcs.h` for DC context/types and `struct dcn_bw_internal_vars`.

## Integration points
Callers in the DML/DCN bandwidth calculation path include this header to run generated auto-calculation phases. It is the compile-time contract between the DML driver code and the formula implementation.

## Risks
The shared mutable state object makes call ordering important; invoking phases out of order can read uninitialized intermediate fields. Prototype changes would ripple into DML callers and generated formula code.

## Test/build signals
Build signals include successful compilation of DML objects that call these functions. Runtime/model signals include expected DML results when all phases are called in the intended order with a populated `dcn_bw_internal_vars`.
