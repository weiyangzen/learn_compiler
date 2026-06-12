# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_debugfs.c

## Purpose
`xe_gsc_debugfs.c` registers a GSC-specific debugfs information file that prints firmware and HECI status for a `struct xe_gsc`.

## Important APIs and Data Structures
The exported API is `xe_gsc_debugfs_register`. Internally, `gsc_info` builds a `drm_printer` from `seq_file`, takes a runtime PM reference, and calls `xe_gsc_print_info`. The file uses a per-registration copy of `struct drm_info_list` so each entry can store its `struct xe_gsc` pointer in `data`.

## Control Flow
Registration allocates a managed copy of `debugfs_list`, fills each entry's `data` with the target GSC, and calls `drm_debugfs_create_files`. When `gsc_info` is read, it recovers the GSC pointer from the DRM info node, resolves the owning Xe device through the enclosing GT, takes runtime PM, and prints the GSC status.

## Dependencies
This file depends on DRM debugfs helpers, managed allocation, `xe_gt_types.h` for container layout, `xe_gsc_print_info`, and `xe_pm` runtime PM guards.

## Integration Points
The file is intended to be called from the uC or GT debugfs registration path with a parent dentry. The printed content is owned by `xe_gsc.c`, so this module remains a thin debugfs adapter.

## Risks
The `drm_info_list` copy is required because the data pointer is instance-specific; using the static array directly would corrupt shared state. The read path wakes the device through runtime PM, so failures in lower GSC print code can affect debugfs reads. If the parent dentry is wrong, the file is registered in the wrong debug hierarchy.

## Test and Build Signals
Build requires debugfs and DRM debugfs helper availability. Runtime validation is the presence of `gsc_info` under the intended GT/uC debugfs directory and successful output from `xe_gsc_print_info` while the device is runtime suspended or active.
