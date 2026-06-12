# Research: sources/linux/net/ceph/ceph_strings.c

## Purpose
Maps Ceph protocol numeric constants to human-readable strings for diagnostics and option printing.

## Important APIs and Data Structures
Functions include `ceph_entity_type_name()`, `ceph_auth_proto_name()`, `ceph_con_mode_name()`, `ceph_osd_op_name()`, `ceph_osd_watch_op_name()`, and `ceph_osd_state_name()`. OSD operation names are generated from `__CEPH_FORALL_OSD_OPS`.

## Control Flow
Each function is a switch over a protocol constant and returns a static string, falling back to `"unknown"` or `"???"` for unrecognized values.

## Dependencies
Depends on Ceph type and OSD operation constants from public Ceph headers and module export support for selected functions.

## Integration Points
Used by auth, OSD, messenger, and debug paths to format protocol, entity, connection mode, OSD op, watch op, and OSD state values. `ceph_entity_type_name()` is exported and used in CephX logs.

## Risks
Missing new protocol constants degrades diagnostics and can obscure failures. String values are not UAPI but are useful for stable debugging output.

## Test/Build Signals
Compilation catches missing macro definitions. Runtime signals are readable logs for auth protocol names, connection modes, OSD op names, watch ops, and OSD state transitions.
