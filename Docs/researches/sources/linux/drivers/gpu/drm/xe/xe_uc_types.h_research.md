# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_types.h

## Purpose
`xe_uc_types.h` defines the aggregate Xe microcontroller object stored per GT.

## Important APIs/Data Structures
`struct xe_uc` contains `struct xe_guc guc`, `struct xe_huc huc`, `struct xe_gsc gsc`, and `struct xe_wopcm wopcm`.

## Control Flow
No control flow is present. The structure layout determines how `xe_uc.c` and component code access each microcontroller subsystem.

## Dependencies
The header includes `xe_gsc_types.h`, `xe_guc_types.h`, `xe_huc_types.h`, and `xe_wopcm_types.h`.

## Integration Points
`struct xe_gt` embeds this aggregate. uC orchestration code initializes and operates all subcomponents through this single object, while debugfs and lifecycle APIs accept `struct xe_uc *`.

## Risks
Embedding all subcomponents means initialization and teardown order must be managed by orchestration code. Size/layout changes can affect GT memory footprint and container-of assumptions in firmware helpers.

## Test/Build Signals
Compile-time signal is successful inclusion by GT/uC code. Runtime validation comes from coordinated GuC/HuC/GSC/WOPCM initialization and teardown.
