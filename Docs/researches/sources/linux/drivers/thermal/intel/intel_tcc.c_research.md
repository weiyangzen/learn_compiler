# Research: sources/linux/drivers/thermal/intel/intel_tcc.c

## Purpose
This file is a library for Intel Thermal Control Circuit MSR access. It provides model-aware helpers for TjMax, TCC offset, and core/package temperature readings.

## Important APIs/Data Structures
`struct temp_masks` stores model-specific masks for TCC offset and digital readout fields. `intel_tcc_cpu_ids[]` maps CPU models to masks during `subsys_initcall`. Exported namespace APIs are `intel_tcc_get_offset_mask()`, `intel_tcc_get_tjmax()`, `intel_tcc_get_offset()`, `intel_tcc_set_offset()`, and `intel_tcc_get_temp()`.

## Control Flow
Initialization selects model-specific masks or keeps defaults. TjMax reads `MSR_IA32_TEMPERATURE_TARGET` bits 23:16. Offset get/set reads or writes bits 31:24 according to the selected mask and rejects locked or unsupported MSRs. Temperature read gets TjMax, reads core or package thermal status, verifies the valid bit, masks the digital readout, and subtracts it from TjMax.

## Dependencies
The library depends on x86 CPU model matching and MSR access helpers. Users import the `INTEL_TCC` namespace.

## Integration Points
Processor thermal, package temperature, SoC DTS, and TCC cooling drivers use these helpers for consistent temperature and TCC offset semantics.

## Risks
Incorrect model masks would produce wrong temperatures or offset bounds. `intel_tcc_set_offset()` is blocked by MSR lock bit and validates against the selected mask. Temperature readings return `-ENODATA` if the thermal status valid bit is not set.

## Test/Build Signals
Build signals are successful namespace exports and imports. Runtime validation includes sane TjMax, valid package/core temperature readings, correct offset range per CPU model, and rejected writes when locked.
