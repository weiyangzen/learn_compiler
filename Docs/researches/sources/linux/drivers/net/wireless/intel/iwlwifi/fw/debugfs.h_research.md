# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/debugfs.h

## Purpose
`debugfs.h` provides the firmware-runtime debugfs registration interface and a no-op fallback when iwlwifi debugfs support is disabled.

## Important APIs/data structures
- `iwl_fwrt_dbgfs_register(struct iwl_fw_runtime *fwrt, struct dentry *dbgfs_dir)` is declared when `CONFIG_IWLWIFI_DEBUGFS` is enabled.
- The disabled configuration defines an inline empty function with the same signature.

## Control flow
Runtime initialization can call `iwl_fwrt_dbgfs_register()` unconditionally. The compiler selects the real registration function or the stub based on `CONFIG_IWLWIFI_DEBUGFS`, avoiding preprocessor conditionals at call sites.

## Dependencies
- Includes `runtime.h` for `struct iwl_fw_runtime`.
- Uses `struct dentry` from the debugfs/VFS context through included runtime headers.

## Integration points
- `init.c` calls this during `iwl_fw_runtime_init()`.
- `debugfs.c` implements the enabled version.

## Risks
- Any new debugfs-only initialization state must be safe to omit in the stubbed build.
- Callers cannot rely on side effects from registration unless they are under the same config guard.

## Test/build signals
- Build matrix should include `CONFIG_IWLWIFI_DEBUGFS=y` and `n`.
- Disabled builds should have no unresolved debugfs symbols and no runtime dependency on initialized debugfs work.
