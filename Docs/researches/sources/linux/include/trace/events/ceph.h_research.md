# Research: sources/linux/include/trace/events/ceph.h

## Purpose
This header defines Ceph filesystem tracepoints for metadata server request lifecycle and capability handling. It covers request submission, suspension, resumption, send, completion, and cap messages.

## Important APIs/Data Structures
It defines `enum ceph_mdsc_suspend_reason` through the `ceph_mdsc_suspend_reasons` symbolic table. Events include `ceph_mdsc_submit_request`, `ceph_mdsc_suspend_request`, `ceph_mdsc_resume_request`, `ceph_mdsc_send_request`, `ceph_mdsc_complete_request`, and `ceph_handle_caps`. Data comes from `struct ceph_mds_client`, `struct ceph_mds_request`, `struct ceph_mds_session`, `struct ceph_vino`, and `struct ceph_inode_info`.

## Control Flow
Request lifecycle events snapshot request tid, MDS op, inode/snap identity where available, session MDS id, suspend reason, error, and latency. Cap handling records MDS id, cap op, vino, sequence, message sequence, and issue sequence. Print paths use Ceph helper functions to name MDS and cap ops.

## Dependencies
It includes `linux/tracepoint.h` and relies on Ceph filesystem internals and helper functions such as `ceph_mds_op_name()`, `ceph_cap_op_name()`, `ceph_ino()`, and `ceph_snap()`.

## Integration Points
CephFS metadata client code can trace MDS request progress and cap message processing under `ceph:*`, aiding diagnosis of suspended requests, MDS routing, latency, and cap sequencing.

## Risks
The enum guard name uses `__NETFS_DECLARE_TRACE_ENUMS_ONCE_ONLY`, which may collide conceptually with other netfs trace enum guards. Request completion latency assumes start and end timestamps are valid and ordered.

## Test/Build Signals
Signals include generated Ceph event formats, symbolic suspend reasons, readable MDS/cap operation names, and runtime traces across request submit/send/complete and cap handling paths.
