# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-srv-sysfs.c

## Purpose

This file implements server-side sysfs exposure for RTRS sessions and paths. It creates the `rtrs-server` class device for a server session, creates per-path kobjects under `paths`, exposes address/HCA/disconnect attributes, and attaches per-path RDMA stats files.

## Important APIs/Data Structures

- `rtrs_srv_create_path_files(struct rtrs_srv_path *srv_path)` creates the session root if needed, adds the path kobject, creates path attributes, and creates the nested `stats` kobject.
- `rtrs_srv_destroy_path_files(struct rtrs_srv_path *srv_path)` removes stats/path attributes and tears down the session root when the last path disappears.
- Path attributes include `hca_name`, `hca_port`, `src_addr`, `dst_addr`, and writable `disconnect`.
- Stats attributes are generated with `STAT_ATTR(struct rtrs_srv_stats, rdma, rtrs_srv_stats_rdma_to_str, rtrs_srv_reset_rdma_stats)`.
- `ktype` releases `struct rtrs_srv_path`; `ktype_stats` releases `struct rtrs_srv_stats` and its per-CPU stats allocation.
- Session root lifetime is coordinated with `srv->dev_ref`, `srv->dev`, and `srv->kobj_paths`.

## Control Flow

- When a server path becomes fully negotiated, `rtrs_srv_create_path_files()` formats a source/destination path name, ensures the session device and `paths` folder exist, initializes the path kobject, creates path attributes, then initializes the stats kobject and stats group.
- Reading HCA and address attributes derives values from `srv_path->s.con[0]`, `srv_path->s.dev`, and stored socket addresses.
- Writing `1` to `disconnect` removes the sysfs file itself with `sysfs_remove_file_self()` before calling `close_path()` to avoid deadlock with active sysfs operations.
- Destroy removes the stats group/kobject first, then removes path attributes and drops the session-root reference.
- The last path destroys `kobj_paths`, unregisters the class device, and drops the final device reference.

## Dependencies

- Includes `rtrs-pri.h`, `rtrs-srv.h`, and `rtrs-log.h`.
- Uses kernel kobject, sysfs, device, mutex, and socket-address formatting helpers.
- Calls `close_path()` and server stats helpers declared in `rtrs-srv.h`.
- Uses shared address formatting from `rtrs.c` through `rtrs_addr_to_str()` and `sockaddr_to_str()`.

## Integration Points

- `rtrs-srv.c` calls `rtrs_srv_create_path_files()` after processing the client info request and calls `rtrs_srv_destroy_path_files()` during close.
- Userspace management can inspect active server paths and request disconnects through the created sysfs tree.
- Stats sysfs integrates with `rtrs-srv-stats.c` and update points in server request processing.
- The class object `rtrs_dev_class` is defined in `rtrs-srv.c` and shared here.

## Risks

- Lifetime is split between path kobject release and normal close cleanup. A path with `kobj.state_in_sysfs` is freed from the kobject release path, while non-sysfs paths free stats/path memory directly.
- `dev_ref` must match path sysfs creation/destruction exactly or the session class device can be leaked or destroyed too early.
- The source/destination attribute names are from the server perspective but constructed with swapped client/server addresses; this can confuse readers if changed without checking ABI expectations.
- Disconnect must remove its own sysfs file before closing the path; reversing that ordering can deadlock.

## Test/Build Signals

- Build signal: server module links `rtrs_srv_create_path_files()` and `rtrs_srv_destroy_path_files()` with class `rtrs_dev_class`.
- Runtime signal: a connected path appears under the `rtrs-server` class with a `paths/<src@dst>/stats/rdma` hierarchy.
- Sysfs signal: reading HCA/address files returns stable values, writing `1` to `disconnect` closes the path and removes the entry.
- Stats signal: reading and resetting `stats/rdma` uses the helper functions from `rtrs-srv-stats.c`.
