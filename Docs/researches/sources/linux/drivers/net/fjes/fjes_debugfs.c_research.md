# Research: sources/linux/drivers/net/fjes/fjes_debugfs.c

## Purpose

This file provides optional debugfs reporting for the fjes driver. It creates a driver root directory, per-adapter directories, and a read-only `status` file that reports endpoint sharing and zone state.

## Important APIs/Data Structures

- `fjes_dbg_init` and `fjes_dbg_exit` create and remove the top-level debugfs directory named after `fjes_driver_name`.
- `fjes_dbg_adapter_init` and `fjes_dbg_adapter_exit` create and remove per-platform-device debugfs directories.
- `fjes_dbg_status_show` emits one line per endpoint showing partner status, same-zone status, and shared/connected state.
- `ep_status_string[]` maps `enum ep_partner_status` values to display strings.
- `DEFINE_SHOW_ATTRIBUTE(fjes_dbg_status)` creates the seq-file file operations.

## Control Flow

- Module init calls `fjes_dbg_init` after the platform device is registered.
- Probe calls `fjes_dbg_adapter_init`, which creates a directory named from `dev_name(&adapter->plat_dev->dev)` and creates `status`.
- Reading `status` walks `hw->max_epid`, skips the local endpoint display fields, and queries `fjes_hw_get_partner_ep_status`, `fjes_hw_epid_is_same_zone`, and `fjes_hw_epid_is_shared`.
- Remove and module exit recursively remove adapter and root directories.

## Dependencies

- `CONFIG_DEBUG_FS`; the whole implementation is compiled only when debugfs support is enabled.
- Linux debugfs and seq-file APIs.
- `struct fjes_adapter`, `struct fjes_hw`, and hardware helper functions declared through `fjes.h`.
- Driver globals such as `fjes_driver_name`.

## Integration Points

- `fjes.h` provides no-op inline stubs when this file is not active, allowing `fjes_main.c` to call debug helpers unconditionally.
- The status display reflects state managed by `fjes_hw.c` and `fjes_main.c`, especially shared memory, zoning, and stop/unshare transitions.
- The per-adapter directory lifecycle is tied to platform probe/remove.

## Risks

- The status file indexes `ep_status_string` by `fjes_hw_get_partner_ep_status`; enum expansion would require updating the string table.
- Debugfs reads do not take the same locks as all update paths, so output is diagnostic and may observe transient endpoint state.
- Adapter debugfs removal must happen before the adapter memory is freed, or `seq_file->private` could point at freed data.
- Root directory creation failure is not handled explicitly, relying on debugfs helpers tolerating error pointers/nulls.

## Test/Build Signals

- Build signal: with `CONFIG_DEBUG_FS=y`, this file must compile and link with `fjes_dbg_*` declarations; without it, the stubs in `fjes.h` are used.
- Runtime signal: `/sys/kernel/debug/fjes/<device>/status` should show endpoint rows with `unshared`, `shared`, `waiting`, or `complete`.
- Lifecycle signal: unloading/removing the driver should remove the debugfs tree without warnings.
- Failure signal: invalid status strings, debugfs use-after-free warnings, or missing per-device directories indicate lifecycle or enum/table mismatches.
