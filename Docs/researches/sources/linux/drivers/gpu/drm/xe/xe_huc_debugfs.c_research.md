# Research: sources/linux/drivers/gpu/drm/xe/xe_huc_debugfs.c

## Purpose
`xe_huc_debugfs.c` registers HuC debugfs reporting. It creates a `huc_info` entry that prints HuC firmware and hardware status through the existing HuC print helper.

## Important APIs/Data Structures
- Public API is `xe_huc_debugfs_register`.
- `debugfs_list` contains one DRM debugfs entry: `huc_info`.
- `huc_info` uses `drm_seq_file_printer` and `xe_huc_print_info`.
- `node_to_huc`, `huc_to_gt`, and `huc_to_xe` are local helpers for recovering device context.

## Control Flow
- Registration allocates a device-managed copy of the DRM info list, stores the HuC pointer in each entry's `data`, and calls `drm_debugfs_create_files`.
- When `huc_info` is read, the handler obtains the HuC pointer, enters runtime PM via `guard(xe_pm_runtime)`, and prints HuC info.

## Dependencies
- Uses DRM debugfs/managed allocation/printing helpers, GT type accessors, HuC print API, and Xe runtime PM.
- Requires a parent debugfs dentry and the device primary DRM minor.

## Integration Points
- Called by GT/uC debugfs setup to add HuC-specific diagnostics under the provided parent directory.
- Delegates all firmware-specific formatting to `xe_huc_print_info`, keeping debugfs code thin.

## Risks
- If managed allocation fails, the debugfs file is silently skipped.
- Runtime PM guard is necessary because `xe_huc_print_info` may read MMIO; removing it risks reading powered-down hardware.
- The DRM info list is copied before data assignment so the static template remains reusable.

## Test/Build Signals
- Build signals require debugfs and DRM helper APIs.
- Runtime signal is a readable `huc_info` debugfs node that reports firmware state without PM or force-wake warnings.
