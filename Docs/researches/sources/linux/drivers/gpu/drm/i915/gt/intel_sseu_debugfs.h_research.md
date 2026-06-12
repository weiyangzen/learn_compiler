# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_sseu_debugfs.h

## Purpose
`intel_sseu_debugfs.h` declares the debugfs-facing SSEU status and registration functions.

## Important APIs/data structures
- Forward declarations: `struct intel_gt`, `struct dentry`, and `struct seq_file`.
- `intel_sseu_status(struct seq_file *m, struct intel_gt *gt)` writes SSEU status into a seq file.
- `intel_sseu_debugfs_register(struct intel_gt *gt, struct dentry *root)` registers SSEU debugfs files under a GT root.

## Control flow
The header has no executable flow. Debugfs initialization code includes it to register files, while top-level debugfs code can call `intel_sseu_status()` directly.

## Dependencies
It intentionally uses forward declarations only and has no includes.

## Integration points
This header connects GT debugfs setup with `intel_sseu_debugfs.c`. It also supports callers that need the status printer without going through the GT-specific debugfs file registration.

## Risks
Callers must pass a valid `seq_file` and `intel_gt`; the header does not expose platform filtering, allocation, or runtime PM details handled by the implementation.

## Test/build signals
There are no local tests. Compilation of debugfs code validates the declarations.
