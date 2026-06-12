# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_debugfs.c

## Purpose
`xe_gt_debugfs.c` creates per-GT debugfs directories and files for inspecting GT topology, engines, register save/restore state, default LRCs, workarounds, MOCS, PAT, power gating, steering, stats, and SR-IOV/uC state. It also exposes debugfs-triggered GT reset controls.

## Important APIs and Data Structures
The exported APIs are `xe_gt_debugfs_register`, `xe_gt_debugfs_simple_show`, and `xe_gt_debugfs_show_with_rpm`. Static debugfs lists split VF-safe files from PF-only files. Custom file operations are generated for `stats`, `force_reset`, and `force_reset_sync` through `DEFINE_SHOW_STORE_ATTRIBUTE`.

## Control Flow
Registration creates `tile#/gt#`, stores `struct xe_gt` in the directory inode private data, registers writable stats/reset files, registers VF-safe DRM info files, conditionally registers PF-only files, registers uC and SR-IOV debugfs subtrees, and creates a compatibility symlink at the DRM minor root. Show callbacks recover `struct xe_gt` from the debugfs node, optionally take runtime PM, and call printer functions stored in `drm_info_list.data`.

## Dependencies
This file depends on Linux debugfs, DRM debugfs helpers, runtime PM, forcewake, GT/MCR/idle/stat/topology modules, GuC hwconfig, hardware engines, LRC, MOCS, PAT, register save/restore and whitelist, SA, SR-IOV PF/VF debugfs, tuning, uC debugfs, and workarounds.

## Integration Points
Device debugfs setup calls `xe_gt_debugfs_register` for each GT. The reset files call `xe_gt_reset_async` or synchronous `xe_gt_reset`. SR-IOV-specific debugfs modules extend this GT directory. uC debugfs registration nests below the same root.

## Risks
Debugfs reset files can alter hardware state and are writable by privileged users. Some show paths require forcewake and may return `-ETIMEDOUT`. VF-safe lists must avoid privileged PF-only registers. The `force_reset` show callbacks still trigger reset for backward compatibility, which can surprise read-only tooling. The directory inode private-data convention must be preserved for shared show helpers.

## Test and Build Signals
Runtime validation includes presence of `tile#/gt#` directories, legacy symlinks, correct VF-safe/PF-only file gating, successful reads under runtime suspend, stats clear on write, and reset controls completing without leaking runtime PM references.
