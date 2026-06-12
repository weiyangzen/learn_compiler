# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_engine_activity_types.h

## Purpose
Defines private state structures used by GuC engine activity accounting, including cached counters, shared-buffer BOs, and device/function grouping.

## Important APIs/Data Structures
- `struct engine_activity` stores active/total counters, CPU timestamps, quanta conversion state, running state, and cached GuC metadata/activity records.
- `struct engine_activity_group` provides a two-dimensional engine array indexed by GuC class and instance.
- `struct engine_activity_buffer` stores the activity and metadata BOs.
- `struct xe_guc_engine_activity` stores support flags, function counts, activity groups, buffers, and timestamp scaling.

## Control Flow
The header has no code flow, but its layout drives the runtime control flow in `xe_guc_engine_activity.c`: one group is used for native mode, an array of groups is used for PF plus VFs, and buffer selection depends on whether `num_functions` is nonzero.

## Dependencies
Depends on Linux integer types and `xe_guc_fwif.h` for firmware record layouts. It forward-references `struct xe_bo` through pointer fields.

## Integration Points
Embedded in `struct xe_guc`. The PMU and SR-IOV activity paths consume this state indirectly through the public engine activity functions.

## Risks
The engine array dimensions must stay synchronized with GuC class and instance limits. Cached firmware records must match the ABI packing in `xe_guc_fwif.h`. A mismatch can corrupt accounting or read wrong buffer offsets.

## Test/Build Signals
Compile-time inclusion validates ABI type availability. Runtime counter sanity, especially across multiple engine classes and SR-IOV function IDs, is the meaningful validation signal.
