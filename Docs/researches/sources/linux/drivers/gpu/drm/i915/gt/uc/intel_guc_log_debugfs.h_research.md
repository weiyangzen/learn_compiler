# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.h

## Purpose
`intel_guc_log_debugfs.h` declares GuC log debugfs registration.

## Important APIs/Data Structures
It forward-declares `struct intel_guc_log` and `struct dentry`, and exports `intel_guc_log_debugfs_register(struct intel_guc_log *log, struct dentry *root)`.

## Control Flow
There is no runtime control flow in the header. It lets GuC debugfs setup delegate log-specific debugfs file creation.

## Dependencies
The header has no includes, keeping users decoupled from log internals and debugfs implementation details.

## Integration Points
`intel_guc_debugfs.c` calls this API to add log dump, load-error dump, log-level, and relay control files.

## Risks
The API assumes the log object and debugfs root live as long as the registered files.

## Test/Build Signals
Compilation validates the registration prototype. Runtime validation is successful creation and operation of GuC log debugfs files.
