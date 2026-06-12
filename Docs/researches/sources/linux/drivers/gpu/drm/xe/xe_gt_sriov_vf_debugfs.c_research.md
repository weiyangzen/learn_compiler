# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.c

## Purpose
Registers VF-specific GT debugfs entries under each GT debugfs directory.

## Important APIs/data structures
Exports `xe_gt_sriov_vf_debugfs_register`. Defines `vf_info` entries for `self_config`, `abi_versions`, and conditionally `runtime_regs`; debug builds also expose `resfix_stoppers`.

## Control flow
Registration asserts VF mode, creates a `vf` directory under the GT debugfs root, stores the GT in `i_private`, creates DRM debugfs info files, and optionally creates an x8 debug control for migration delay injection.

## Dependencies
Depends on Linux debugfs, DRM debugfs helpers, GT debugfs simple show, VF print helpers, and SR-IOV mode checks.

## Integration points
The printed data comes from `xe_gt_sriov_vf.c`. `resfix_stoppers` feeds debug wait injection in post-migration recovery.

## Risks
The debug delay knob can intentionally stall migration recovery and is only for debug/testing. Runtime register visibility depends on debug config.

## Test/build signals
Check debugfs entries under VF GT directories and verify conditional `runtime_regs`/`resfix_stoppers` presence with debug configs.
