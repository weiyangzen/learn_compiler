# Research: sources/linux/drivers/block/rnbd/rnbd-srv-sysfs.c

## Purpose
This file exposes RNBD server state through sysfs. It creates a `rnbd-server/ctl/devices` hierarchy, a kobject for each exported local block device, and nested per-session entries showing how each client session has opened that device.

## Important APIs/Data Structures
- `rnbd_srv_create_dev_sysfs` creates a device kobject named after the backing block device and a `sessions` child directory with a `block_dev` symlink back to the real disk.
- Session-device attributes are `access_mode`, `read_only`, `mapping_path`, and writable `force_close`.
- `rnbd_srv_create_dev_session_sysfs` and `rnbd_srv_destroy_dev_session_sysfs` manage per-session bindings under a device.
- `rnbd_srv_create_sysfs_files` and `rnbd_srv_destroy_sysfs_files` manage the top-level class/device objects.
- Kobject release functions delegate final object destruction to `rnbd_destroy_sess_dev` or `kfree`, so sysfs lifetime is tied back into server reference management.

## Control Flow
During an `OPEN` request, the server allocates or finds the backing `rnbd_srv_dev`, creates its sysfs node if needed, then creates a session-specific child entry. A user can inspect attributes or write `1` to `force_close`, which calls `rnbd_srv_sess_dev_force_close`. On close or disconnect the session entry is removed first, then object release finishes destruction.

## Dependencies
Depends on kernel kobject/sysfs/device APIs and the RNBD server structures and force-close helper from `rnbd-srv.c`.

## Integration Points
This file is purely auxiliary to `rnbd-srv.c`, which decides when a server device or session-device binding exists. Sysfs write paths feed back into the server implementation by triggering forced close of a client mapping.

## Risks
The forced-close path is intentionally careful: it removes the triggering sysfs file first to avoid deadlock and relies on session locking to serialize with protocol-driven close. As with most kobject code, double-destruction and ordering bugs are the main hazards.

## Test/Build Signals
No local tests are present. Runtime signals are successful sysfs creation per opened device/session and clean teardown without dangling kobjects or duplicate removal warnings.
