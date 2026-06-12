# Research: sources/linux/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.h

## Purpose
Defines shared data structures, attribute indices, agent-type masks, and helper prototypes for Intel uncore frequency backend drivers.

## Important APIs/Data Structures
`struct uncore_data` stores package id, domain id, fabric cluster id, agent type mask, valid control mask, current/initial/min/max frequency values, kobject pointers, and attribute descriptors. `enum uncore_index` names backend callback indices such as min, max, current, and initial frequency. Agent type masks identify core, cache, memory, and IO domains.

## Control Flow
The header has no runtime flow. Backends fill `struct uncore_data`, call `uncore_freq_add_entry()`, and implement read/write callbacks matching `uncore_freq_common_init()`.

## Dependencies
Includes kernel kobject/types support indirectly through users. The implementation in `uncore-frequency-common.c` owns sysfs behavior and callback dispatch.

## Integration Points
Used by legacy and TPMI uncore frequency drivers to share one user-visible sysfs layout.

## Risks
The `valid_mask` and enum indices must remain aligned with common show/store handlers. Backends must initialize metadata before registration because sysfs show functions read these fields directly.

## Test/Build Signals
Build signals are prototype or struct field mismatches. Runtime validation is successful sysfs entry registration with correct domain/package/agent metadata and frequency controls.
