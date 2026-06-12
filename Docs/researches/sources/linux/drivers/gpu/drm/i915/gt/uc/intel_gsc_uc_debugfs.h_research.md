# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_debugfs.h

## Purpose
This header declares the GSC UC debugfs registration hook.

## Important APIs/Data Structures
It forward declares `struct intel_gsc_uc` and `struct dentry`, and declares `intel_gsc_uc_debugfs_register(struct intel_gsc_uc *gsc, struct dentry *root)`.

## Control Flow
There is no executable flow. The implementation creates debugfs files under the provided root.

## Dependencies
It depends only on forward-declared debugfs and GSC types.

## Integration Points
GT debugfs setup code uses this declaration to attach GSC diagnostics.

## Risks
The interface does not report errors; debugfs registration is best-effort.

## Test/Build Signals
Build success confirms the declaration matches implementation. Runtime signal is presence of the GSC debugfs file.
