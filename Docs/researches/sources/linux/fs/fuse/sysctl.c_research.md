# Research: sources/linux/fs/fuse/sysctl.c

## Purpose
Registers FUSE sysctl knobs under `fs/fuse` for global request sizing and timeout limits.

## Important APIs and Data Structures
- `fuse_sysctl_register()` registers the sysctl table.
- `fuse_sysctl_unregister()` unregisters it and clears the header pointer.
- `fuse_sysctl_table` exposes `max_pages_limit`, `default_request_timeout`, and `max_request_timeout`.
- `sysctl_fuse_max_pages_limit` and `sysctl_fuse_req_timeout_limit` cap writable values at `65535`.

## Control Flow
Module initialization code elsewhere calls `fuse_sysctl_register()`, which invokes `register_sysctl("fs/fuse", fuse_sysctl_table)` and returns `-ENOMEM` if registration fails. Teardown calls `fuse_sysctl_unregister()`, which unregisters the saved table header.

## Dependencies
Depends on Linux sysctl support and global FUSE variables declared in `fuse_i.h`: `fuse_max_pages_limit`, `fuse_default_req_timeout`, and `fuse_max_req_timeout`.

## Integration Points
Provides runtime tuning for FUSE connection initialization and request timeout behavior. The max-page bound is aligned with the `u16` `fuse_init_out` protocol limit; timeout bounds match `u16` request timeout fields.

## Risks
The table uses global mutable settings, so changes affect future FUSE behavior broadly rather than one mount. A missing unregister would leave stale proc/sys entries. The max values are protocol-derived and should change only with protocol field width changes.

## Test and Build Signals
Build signals include `CONFIG_SYSCTL` support and the global FUSE tunables resolving. Runtime signals include `/proc/sys/fs/fuse/max_pages_limit`, `default_request_timeout`, and `max_request_timeout` accepting values only within their min/max ranges.
