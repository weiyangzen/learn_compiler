# Research: sources/linux/drivers/block/rnbd/rnbd-clt-sysfs.c

## Purpose
This file implements the RNBD client sysfs control plane. It creates a `rnbd-client/ctl` control device for mapping remote devices and per-device sysfs nodes for state inspection, resize, remap, and unmap operations.

## Important APIs/Data Structures
- `rnbd_clt_parse_map_options` parses `map_device` input into session name, RTRS paths, destination port, device path, access mode, and poll-queue count.
- `struct rnbd_map_options` is the temporary parsing bundle used to fill caller-owned buffers.
- Device attributes expose `state`, `session`, `mapping_path`, `access_mode`, `nr_poll_queues`, `unmap_device`, `resize`, and `remap_device`.
- `rnbd_clt_add_dev_kobj` and `rnbd_clt_add_dev_symlink` create a per-disk `rnbd` kobject under the block device and a symlink under `/sys/class/rnbd-client/ctl/devices`.
- `rnbd_clt_create_sysfs_files` and `rnbd_clt_destroy_sysfs_files` build and tear down the top-level class/device hierarchy.

## Control Flow
The top-level path is `map_device_store`: allocate path storage, parse the string command, call `rnbd_clt_map_device`, then create the per-device kobject and block-device symlink. Per-device write handlers dispatch into `rnbd_clt_unmap_device`, `rnbd_clt_resize_disk`, or `rnbd_clt_remap_device`. Destruction unwinds links, kobjects, and the control device.

## Dependencies
Depends on kernel sysfs and device APIs, parser helpers, networking/RDMA address parsing via `rtrs_addr_to_sockaddr`, and the core RNBD client implementation in `rnbd-clt.c`.

## Integration Points
This is the user-facing management interface for the RNBD client module. It translates text commands into calls on `rnbd_clt_map_device` and related lifecycle helpers, and it mirrors device state from `struct rnbd_clt_dev`.

## Risks
The file handles delicate lifetime races. It explicitly takes a module reference around unmap to avoid racing module unload, and it has special handling to avoid sysfs warnings when manual unmap and module teardown remove the same symlink. Input parsing is strict but capped at six paths, so operational tooling must stay within that limit.

## Test/Build Signals
There are no dedicated tests. Build and runtime signals are successful class/device registration and correct sysfs behavior; failures are surfaced through kernel logs and errno returns on sysfs writes.
