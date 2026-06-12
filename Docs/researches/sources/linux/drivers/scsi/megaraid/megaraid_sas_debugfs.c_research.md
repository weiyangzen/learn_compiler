# Research: sources/linux/drivers/scsi/megaraid/megaraid_sas_debugfs.c

## Purpose

`megaraid_sas_debugfs.c` provides optional debugfs support for the MegaRAID SAS driver. When `CONFIG_DEBUG_FS` is enabled, it creates a global `megaraid_sas` debugfs directory, creates a per-adapter directory named after the SCSI host, and exposes a read-only `raidmap_dump` file for Fusion adapters. When debugfs is disabled, the same lifecycle functions compile as no-op stubs so the base driver can call them unconditionally.

## Important APIs and Data Structures

- `struct dentry *megasas_debugfs_root` is the global debugfs root for the driver.
- `megasas_init_debugfs()` creates `/sys/kernel/debug/megaraid_sas`.
- `megasas_exit_debugfs()` recursively removes the global debugfs root.
- `megasas_setup_debugfs(struct megasas_instance *instance)` creates a per-adapter `scsi_host%d` directory and the `raidmap_dump` file.
- `megasas_destroy_debugfs(struct megasas_instance *instance)` recursively removes the per-adapter debugfs tree.
- `megasas_debugfs_raidmap_fops` wires `.open`, `.read`, and `.release` for the `raidmap_dump` file.
- `struct megasas_debugfs_buffer` is allocated during open and stores a pointer/length pair for `simple_read_from_buffer`.
- `struct fusion_context` supplies `ld_drv_map[(instance->map_id & 1)]` and `drv_map_sz`, which are the actual RAID map data exposed through debugfs.

## Control Flow

At module initialization, the base driver calls `megasas_init_debugfs`, which attempts to create the top-level debugfs directory. If creation fails, it logs an informational message and leaves the root absent.

During adapter probe, the base driver calls `megasas_setup_debugfs(instance)`. This function only creates entries when `instance->ctrl_context` is present, so the exposed `raidmap_dump` file is limited to Fusion-style controllers. It formats a per-adapter directory name as `scsi_host%d`, creates the directory if not already present, and then creates the read-only `raidmap_dump` file with the adapter instance as `i_private`.

When a user opens `raidmap_dump`, `megasas_debugfs_raidmap_open` obtains the adapter instance from `inode->i_private`, fetches the Fusion context, allocates a small debug buffer object, points that object at the current driver RAID map selected by `instance->map_id & 1`, records `fusion->drv_map_sz`, and stores the object in `file->private_data`.

Reads call `megasas_debugfs_read`. The read path validates that the private debug object and backing buffer exist, then delegates offset-aware copying to `simple_read_from_buffer`.

Release calls `megasas_debugfs_release`, clears `file->private_data`, and frees the small debug object. The RAID map itself is not freed here because it is owned by the adapter/Fusion context, not by the debugfs open instance.

Adapter teardown calls `megasas_destroy_debugfs`, which recursively removes the per-adapter directory. Module unload calls `megasas_exit_debugfs`, which recursively removes the global debugfs root.

## Dependencies

- Linux debugfs APIs: `debugfs_create_dir`, `debugfs_create_file`, `debugfs_remove`, and `debugfs_remove_recursive`.
- Linux file API and buffer helper: `struct file_operations`, `simple_read_from_buffer`, `inode->i_private`, and `file->private_data`.
- Kernel allocation APIs through local allocation helpers such as `kzalloc_obj` and `kfree`.
- Local MegaRAID definitions from `megaraid_sas.h` and `megaraid_sas_fusion.h`, especially `struct megasas_instance`, `struct fusion_context`, and `struct megasas_debugfs_buffer`.
- SCSI host metadata via `instance->host->host_no`, used to name per-adapter directories.

## Integration Points

- `megaraid_sas_base.c` declares and calls the debugfs lifecycle functions during module init/exit and adapter probe/remove.
- The file exports `megasas_debugfs_root` so the base driver can reference the debugfs root symbol.
- The per-adapter debugfs hierarchy is tied to `struct megasas_instance` lifetime. `instance->debugfs_root` and `instance->raidmap_dump` are populated here and removed on adapter destruction.
- The `raidmap_dump` file integrates directly with Fusion RAID map state by exposing `fusion->ld_drv_map[(instance->map_id & 1)]`.
- The `CONFIG_DEBUG_FS` guard keeps the base driver independent of debugfs availability; no-op functions preserve call sites when debugfs support is compiled out.

## Risks

- `raidmap_dump` exposes a pointer to the live Fusion driver RAID map at open time. If the adapter is removed or the map storage is freed while a debugfs file remains open, the private debug buffer can point at invalid memory unless higher-level teardown prevents concurrent use.
- The open path assumes `instance->ctrl_context` is valid when called. Setup only creates the file for Fusion contexts, but stale dentries or lifetime bugs could violate that assumption.
- The release function declares `struct megasas_debug_buffer *debug` while open/read use `struct megasas_debugfs_buffer`. If these are not compatible typedefs or aliases in local headers, this is a type-name mismatch risk even though only `kfree` is performed.
- Error handling in `megasas_setup_debugfs` removes the per-adapter directory if file creation fails, but it does not clear `instance->debugfs_root` after removal in this file. Callers must tolerate stale fields or avoid reusing them after failure.
- Debugfs has no stable userspace ABI guarantee, but the dumped binary RAID map can still become a practical diagnostic dependency for users or tooling.

## Test and Build Signals

- With `CONFIG_DEBUG_FS=y`, this file should build the real debugfs implementation and require valid debugfs APIs and local MegaRAID structures.
- With `CONFIG_DEBUG_FS` disabled, the stub implementations should build and allow the base driver to link without debugfs support.
- Runtime success signals include creation of the global `megaraid_sas` directory, per-adapter `scsi_host%d` directories, and read-only `raidmap_dump` files for Fusion adapters.
- Runtime failure signals are logged through `pr_info` for global root creation failure and `dev_err` for per-adapter directory or file creation failure.
- A practical read test is opening and reading `raidmap_dump`; successful reads should return up to `fusion->drv_map_sz` bytes via `simple_read_from_buffer` and respect file offsets.
- No standalone unit tests are present in this source file. Validation depends on kernel build coverage with both debugfs configurations and runtime probing of a Fusion adapter.
