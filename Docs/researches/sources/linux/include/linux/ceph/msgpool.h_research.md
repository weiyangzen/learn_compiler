# Research: sources/linux/include/linux/ceph/msgpool.h

## Purpose
Declares a small wrapper around kernel mempools for reusable Ceph messages of a fixed type and front length.

## Important APIs/Data Structures
- `struct ceph_msgpool` contains a mempool pointer, message type, front length, and pool name.
- `ceph_msgpool_init()` creates the backing pool with a minimum allocation count.
- `ceph_msgpool_get()` obtains a message, optionally permitting allocation failure.
- `ceph_msgpool_put()` returns a message to the pool.
- `ceph_msgpool_destroy()` tears down resources.

## Control Flow
Subsystem setup initializes pools, request/reply paths borrow messages, normal completion or error paths return them, and shutdown destroys the pool after all users have drained.

## Dependencies
Includes `linux/mempool.h` and relies on `struct ceph_msg` from messenger declarations.

## Integration Points
`struct ceph_osd_client` embeds operation and reply message pools. The pool interacts directly with `ceph_msg` allocation/reference behavior in `messenger.h`.

## Risks
Returning a message to the wrong pool or leaking pooled messages can exhaust the mempool. Front length/type mismatches can cause wire-format bugs. Destroying a pool while requests remain in flight is unsafe.

## Test/Build Signals
Build signals include unresolved mempool or ceph_msg declarations. Runtime tests should cover pool init failure, get/put under memory pressure, can-fail behavior, and OSD client shutdown with outstanding requests drained.
