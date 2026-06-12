# Research: sources/linux/drivers/interconnect/debugfs-client.c

## Purpose
`debugfs-client.c` implements an intentionally hidden debugfs test client for manually issuing interconnect path gets and bandwidth votes from debugfs. By default it compiles to a stub because write access is considered dangerous and requires source modification to enable `INTERCONNECT_ALLOW_WRITE_DEBUGFS`.

## Important APIs/Data Structures
The public entry point is `icc_debugfs_client_init(struct dentry *icc_dir)`. When enabled with `CONFIG_DEBUG_FS`, state includes a synthetic `platform_device`, current `struct icc_path *`, RCU-managed `src_node`/`dst_node` strings, vote fields `avg_bw`, `peak_bw`, `tag`, and a cached `debugfs_paths` list of `struct debugfs_path`.

## Control Flow
Initialization allocates and registers `icc-debugfs-client`, creates `test_client`, and exposes `src_node`, `dst_node`, `get`, `avg_bw`, `peak_bw`, `tag`, and `commit` files. Writing `get` locks the client, reads source/destination strings under RCU, reuses a cached path if present, or duplicates names and calls private `icc_get()`. Writing `commit` sets the path tag and calls `icc_set_bw()` with the configured vote.

## Dependencies
The active implementation depends on debugfs, platform devices, RCU string handling from `debugfs_create_str()`, the core `icc_get()` prototype in `internal.h`, and normal `icc_set_tag()`/`icc_set_bw()` consumer APIs.

## Integration Points
`core.c` calls `icc_debugfs_client_init()` during `icc_init()`. The client creates a synthetic device so provider and request debug output can attribute votes to a device.

## Risks
The file caches paths and never frees them in the enabled implementation, which is acceptable only for a manually enabled debug/testing path. User-provided node names directly drive global path lookup and bandwidth programming, so incorrect use can affect live interconnect performance and power states. Error cleanup is careful for allocation and `icc_get()` failures but no teardown callback is present.

## Test/Build Signals
Normal builds get a no-op `icc_debugfs_client_init()`. The write-capable path is gated by both a source-level macro and `CONFIG_DEBUG_FS`, so automated build coverage exists mainly for the stub unless a developer locally enables the macro.
