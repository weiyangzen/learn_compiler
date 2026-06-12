# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.h

## Purpose
`intel_guc_debugfs.h` declares the top-level GuC debugfs registration hook.

## Important APIs/Data Structures
It forward-declares `struct intel_guc` and `struct dentry`, and exports `intel_guc_debugfs_register(struct intel_guc *guc, struct dentry *root)`.

## Control Flow
The header has no runtime control flow. It allows the broader GT/UC debugfs setup path to call into GuC-specific registration.

## Dependencies
No implementation headers are included, minimizing coupling to debugfs users that only need the registration prototype.

## Integration Points
The implementation registers GuC status, context, SLPC, scheduler, and log files under the supplied debugfs root.

## Risks
The API assumes `root` is a valid debugfs directory and that the `intel_guc` lifetime covers registered files.

## Test/Build Signals
Compilation verifies the registration prototype against callers and implementation. Runtime validation is file creation under the GuC/GT debugfs hierarchy.
