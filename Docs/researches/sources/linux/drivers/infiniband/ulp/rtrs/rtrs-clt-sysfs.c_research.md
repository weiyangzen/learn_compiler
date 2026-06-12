# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-clt-sysfs.c

## Purpose

`rtrs-clt-sysfs.c` exposes RTRS client session, path, and statistics controls through sysfs. It provides root client attributes for reconnect limits, multipath policy, and adding paths; per-path attributes for state, reconnect/disconnect/remove actions, HCA/address/latency information; and per-path statistics groups.

## Important APIs/Data Structures

- Root device attributes: `max_reconnect_attempts`, `mpath_policy`, and `add_path`.
- Per-path kobject attributes: `state`, `reconnect`, `disconnect`, `remove_path`, `hca_name`, `hca_port`, `src_addr`, `dst_addr`, and `cur_latency`.
- Stats attributes created with `STAT_ATTR`: `cpu_migration_from`, `cpu_migration_to`, `reconnects`, `rdma`, and `reset_all`.
- Exported lifecycle functions: `rtrs_clt_create_path_files()`, `rtrs_clt_destroy_path_files()`, `rtrs_clt_create_sysfs_root_files()`, and `rtrs_clt_destroy_sysfs_root()`.
- Kobject types `ktype_sess` and `ktype_stats` define release callbacks for paths and stats.

## Control Flow

Root attribute stores parse and validate user input. `max_reconnect_attempts_store()` accepts values from `-1` to `9999` and calls `rtrs_clt_set_max_reconnect_attempts()`. `mpath_policy_store()` accepts numeric policy values or string aliases for round-robin, min-inflight, and min-latency. `add_path_store()` parses `[source@]destination` into socket addresses and calls `rtrs_clt_create_path_from_sysfs()`.

Per-path actions require `echo 1`. Reconnect calls `rtrs_clt_reconnect_from_sysfs()`, disconnect calls `rtrs_clt_close_conns()`, and remove calls `rtrs_clt_remove_path_from_sysfs()` with the active sysfs attribute so self-removal can be coordinated. Per-path read attributes expose state, HCA metadata, source/destination addresses, and current heartbeat latency.

Path creation formats the address pair into a kobject name, initializes the path kobject under the session's paths directory, creates the path attribute group, creates a nested `stats` kobject, and then creates the stats group. Error paths unwind partially created kobjects/groups. Destruction removes the stats kobject, optionally removes the sysfs file that triggered self-removal, and deletes the path kobject. Root destruction removes the root group and optional paths kobject.

## Dependencies

The file depends on `rtrs-pri.h`, `rtrs-clt.h`, and `rtrs-log.h` for client/session/path types and helper APIs. It uses kobjects, device attributes, sysfs emit helpers, sockaddr conversion helpers, string parsing, and per-CPU stat release.

## Integration Points

- Binds stats functions from `rtrs-clt-stats.c` into sysfs attributes.
- Calls main client control functions for reconnect, disconnect, path creation, and path removal.
- Provides user-visible control plane for RTRS client multipathing and path management.
- Kobject release callbacks free client path objects and stats objects through `free_path()` and `free_percpu()`.

## Risks

- Sysfs store handlers mutate session policy and reconnect settings without visible locking in this file; correctness depends on the underlying client fields/functions tolerating concurrent access.
- Path removal can be initiated from its own sysfs file, requiring `sysfs_remove_file_self()` to avoid use-after-free races.
- Kobject error unwinding is multi-step; missing a `put` or group removal can leak objects or call release twice.
- Address parsing and kobject naming use `NAME_MAX`; long or malformed addresses must remain bounded.
- `mpath_policy_store()` has prefix-style string comparisons, so unexpected longer strings sharing prefixes could be accepted.

## Test/Build Signals

- Build validates all external client helper declarations and `STAT_ATTR` macro use.
- Runtime sysfs tests should cover valid/invalid reconnect limits, all multipath aliases, path add parsing, per-path reconnect/disconnect/remove actions, and stats reset/read behavior.
- Kobject lifetime tests should repeatedly add/remove paths, including self-removal, and check for leaks or warnings.
