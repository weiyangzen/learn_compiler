# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_control.h

## Purpose
Declares device-level SR-IOV PF VF-control APIs.

## Important APIs/Data Structures
- Pause/resume/stop/reset and FLR APIs.
- Save/restore trigger and finish APIs.

## Control Flow
No implementation is present; callers invoke these functions to coordinate all GTs.

## Dependencies
Forward-declares `struct xe_device`.

## Integration Points
Used by PF debugfs control files and other PF management paths.

## Risks
Callers must pass valid nonzero VF identifiers for VF-specific operations and hold any higher-level policy locks required by the caller context.

## Test/Build Signals
Compiler coverage checks declarations against `xe_sriov_pf_control.c` and debugfs users.
