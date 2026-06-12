# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.h

## Purpose
`intel_guc_slpc.h` declares the public GuC SLPC frequency-management interface and selection helpers.

## Important APIs/Data Structures
It defines `SLPC_MAX_FREQ_MHZ`, includes SLPC state types, and exports lifecycle, frequency, boost, media ratio, power profile, strategy, PM interrupt, and info-print APIs. Inline helpers expose supported/wanted/used state using GuC submission state.

## Control Flow
The inline flow is support state from early detection, wanted state from selection, and used state when GuC submission is active and SLPC is wanted. Runtime control is implemented in `intel_guc_slpc.c`.

## Dependencies
It includes `intel_guc_submission.h` and `intel_guc_slpc_types.h`, and forward-declares `intel_gt` and `drm_printer`.

## Integration Points
UC init/enable code uses lifecycle APIs. Frequency sysfs/debugfs and submission waitboost code use setter/getter and boost APIs. GT PM setup can call `intel_guc_pm_intrmsk_enable()`.

## Risks
Callers must gate operations with `intel_guc_slpc_is_used()` or otherwise ensure GuC submission and SLPC shared data are initialized. Frequency inputs are MHz values and must fit implementation bounds.

## Test/Build Signals
Compilation validates API use across UC, PM, submission, and debugfs code. Runtime signals are successful SLPC enable and coherent min/max/boost values in SLPC info output.
