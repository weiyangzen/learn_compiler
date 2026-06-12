# Research: sources/linux/drivers/block/rnbd/rnbd-clt.h

## Purpose
This header defines the RNBD client-side object model shared by the client implementation and sysfs control plane. It establishes the session, device, queue, and in-flight user-I/O unit shapes used to map remote block devices over RTRS/RDMA.

## Important APIs/Data Structures
- `enum rnbd_clt_dev_state` tracks lifecycle from `DEV_STATE_INIT` through mapped, disconnected, and unmapped states.
- `struct rnbd_iu` represents an in-flight RNBD operation or control message, bundling the request/buffer pointer, RTRS permit, scatter-gather table, completion state, work item, and refcount.
- `struct rnbd_clt_session` owns the RTRS session, queue-depth and capability data, blk-mq tag set, per-CPU requeue lists, and the list of mapped devices.
- `struct rnbd_clt_dev` models one exported remote block device, including sysfs kobject, request queue, gendisk, access mode, size, and teardown work item.
- Exported entry points are `rnbd_clt_map_device`, `rnbd_clt_unmap_device`, `rnbd_clt_remap_device`, `rnbd_clt_resize_disk`, and the sysfs create/destroy helpers.

## Control Flow
The header implies a two-level lifecycle: sessions are created or reused first, then devices bind to a session and become blk-mq disks. I/O completion and user-message completions are funneled through `rnbd_iu` and its wait queue/work item.

## Dependencies
Depends on Linux wait queues, networking headers, blk-mq, refcounting, RTRS types, and protocol/logging headers.

## Integration Points
`rnbd-clt.c` implements the exported mapping and I/O logic. `rnbd-clt-sysfs.c` exposes management operations around these structures. `rnbd-proto.h` defines the wire format they carry.

## Risks
The design is concurrency-heavy: session/device refcounts, per-CPU requeue lists, and kobject teardown must stay consistent. `rnbd-log.h` includes this header and is itself included here via `rnbd-proto.h`, so include-order discipline matters.

## Test/Build Signals
Build signals are indirect: consumers rely on the declared struct layouts and prototypes, and module init paths in `rnbd-clt.c` validate protocol structure sizes with `BUILD_BUG_ON`.
