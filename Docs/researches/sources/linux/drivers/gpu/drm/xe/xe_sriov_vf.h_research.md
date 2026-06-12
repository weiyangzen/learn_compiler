# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vf.h

## Purpose
Declares VF-side SR-IOV lifecycle, migration, and debugfs entry points.

## Important APIs/Data Structures
The header exposes early and late initialization, migration support query/disable helpers, and debugfs registration for a VF `xe_device`.

## Control Flow
VF device setup calls early init for prerequisite checks, late init for GuC/CCS-dependent setup, and debugfs registration when debugfs is available.

## Dependencies
Uses Linux types and forward declarations for `xe_device` and `dentry`.

## Integration Points
Included by VF device bring-up, CCS code, and debugfs registration paths.

## Risks
The migration disable helper is variadic and logs a formatted reason; callers must pass valid format arguments and only use it in VF context.

## Test/Build Signals
Compile coverage should include VF initialization and CCS users. Runtime signals are migration-supported state and VF debugfs file creation.
