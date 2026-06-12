# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_debugfs.c

## Purpose

`ice_debugfs.c` provides minimal debugfs directory lifecycle support for the ICE driver. It creates a module-level debugfs root and per-PF directories named by PCI device, and removes them during PF or module teardown.

## Important APIs and Data Structures

- `ice_debugfs_init()` creates the root debugfs directory using `KBUILD_MODNAME`.
- `ice_debugfs_exit()` removes the root recursively and clears the global pointer.
- `ice_debugfs_pf_init(struct ice_pf *pf)` creates a PF-specific directory under the root and stores it in `pf->ice_debugfs_pf`.
- `ice_debugfs_pf_deinit(struct ice_pf *pf)` removes the PF-specific directory recursively and clears the PF pointer.
- Static global `ice_debugfs_root` stores the root `struct dentry *`.

## Control Flow

Module or driver initialization calls `ice_debugfs_init()` before PF setup. Each PF calls `ice_debugfs_pf_init()` to create its directory. PF teardown calls `ice_debugfs_pf_deinit()`, and module or driver exit calls `ice_debugfs_exit()` to remove the root tree.

## Dependencies

- Includes `<linux/debugfs.h>` and `ice.h`.
- Uses `debugfs_create_dir()`, `debugfs_remove_recursive()`, `IS_ERR()`, `PTR_ERR()`, `pci_name()`, and `pr_info()`.
- Depends on `struct ice_pf` containing `pdev` and `ice_debugfs_pf`.

## Integration Points

- Driver probe/remove or PF lifecycle code uses the PF init/deinit helpers.
- Other debugfs feature files can add entries under `pf->ice_debugfs_pf` after it is created.
- Module lifecycle code owns root creation and cleanup.

## Risks

- If root creation fails, `ice_debugfs_root` may be an error pointer and PF init will attempt to use it as parent unless caller sequencing or debugfs behavior avoids issues.
- No entries are created here beyond directories, so feature-specific debugfs files must handle their own cleanup under the PF directory.
- Debugfs is optional and should not be relied on for functional behavior.

## Test and Build Signals

- Build requires `CONFIG_DEBUG_FS`-compatible kernel headers; debugfs APIs compile even when debugfs is disabled depending on kernel config stubs.
- Runtime signals are root directory presence under debugfs and per-PCI-device subdirectories after PF probe.
- Teardown tests should verify recursive removal and nulling of PF/root pointers.
