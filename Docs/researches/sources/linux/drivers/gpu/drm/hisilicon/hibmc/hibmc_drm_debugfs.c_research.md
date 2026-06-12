# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_debugfs.c

## Purpose
- Provides a DRM debugfs control file for the hibmc DP colorbar generator.
- Lets developers inspect and update the cached DP colorbar configuration from debugfs.

## Important APIs/Data Structures
- `hibmc_control_write()` parses four numeric fields into `struct hibmc_dp_cbar_cfg`.
- `hibmc_dp_dbgfs_show()` prints the cached colorbar configuration.
- `hibmc_dbg_fops` wires write/read/open/seek/release handlers for the debugfs file.
- `hibmc_debugfs_init()` creates `colorbar-cfg` under the connector debugfs root.

## Control Flow
- A write shorter than `MAX_BUF_SIZE` is copied from userspace, NUL-terminated, parsed as enable/self-timing/dynamic-rate/pattern, range-checked, guarded by `drm_dev_enter()`, and applied via `hibmc_dp_set_cbar()`.
- A read opens a single-file seq view and reports the current cached configuration while the DRM device is entered.
- File lifetime is delegated to the DRM debugfs directory cleanup.

## Dependencies
- Depends on debugfs, seq_file, DRM debugfs/file helpers, and the hibmc DP colorbar API.
- Uses `drm_dev_enter()` / `drm_dev_exit()` to avoid accessing an unplugged or unregistering DRM device.

## Integration Points
- Registered through the DP connector's `.debugfs_init` callback in `hibmc_drm_dp.c`.
- Directly drives DP hardware colorbar registers through `hibmc_dp_set_cbar()`.

## Risks
- Input grammar is terse and numeric; invalid values return `-EINVAL` without detailed diagnostics.
- The comment says `0: enable, 1: disable`, while the implementation treats nonzero `enable` as enabled, so user expectations can be inverted.
- Pattern validation is hardcoded to `<= 9`, matching the current enum/table but requiring updates if patterns change.

## Test/Build Signals
- Build requires `CONFIG_DEBUG_FS`-compatible DRM debugfs APIs.
- Runtime validation is writing and reading `colorbar-cfg`, observing colorbar enable/disable and pattern changes, and confirming device removal does not leave stale MMIO access.
