# Research: sources/linux/drivers/block/rnbd/rnbd-srv.h

## Purpose
This header defines the RNBD server-side state model used to expose local block devices to remote RNBD clients over RTRS.

## Important APIs/Data Structures
- `struct rnbd_srv_session` stores one RTRS server session, including session name, queue depth, negotiated protocol version, and an `xarray` mapping device IDs to session-device bindings.
- `struct rnbd_srv_dev` represents one exported local block device, with a sysfs kobject, per-device session list, write-open count, and kref-managed lifetime.
- `struct rnbd_srv_sess_dev` binds a server session to a specific opened block device and records the file handle, device ID, access mode, readonly state, sysfs node, and completion used during destruction.
- Exported helpers cover sysfs creation/destruction, forced close, and final destruction of a session-device binding.

## Control Flow
The header implies a three-tier model: a session receives messages, resolves a `device_id` through its `xarray`, and forwards operations to a `rnbd_srv_sess_dev`, which in turn references a shared `rnbd_srv_dev`.

## Dependencies
Relies on Linux primitive types, `idr`/`xarray`, `kref`, RTRS interfaces, and the shared RNBD protocol and logging headers.

## Integration Points
`rnbd-srv.c` implements message handling and lifetime management; `rnbd-srv-sysfs.c` exposes per-device and per-session sysfs state based on these structures. Tracepoints in `rnbd-srv-trace.h` reference `rnbd_srv_session`.

## Risks
The shared-device versus per-session binding split is subtle. Correctness depends on kref discipline, `xarray` updates, and `keep_id` handling during forced close so reconnecting clients do not observe invalid ID reuse.

## Test/Build Signals
The header itself has no tests, but consumers exercise its layout heavily. Server init code validates protocol sizes and fails module load if the broader RNBD stack cannot initialize.
