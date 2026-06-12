# Research: sources/linux/drivers/infiniband/core/restrack.h

## Purpose

`restrack.h` is the internal header for RDMA resource tracking. It defines the per-device root structure and declares the functions that initialize, publish, annotate, and remove tracked RDMA resources.

## Important APIs/Data Structures

- `struct rdma_restrack_root` contains an XArray `xa` and cyclic allocator cursor `next_id`.
- `rdma_restrack_init()` and `rdma_restrack_clean()` manage per-device root allocation.
- `rdma_restrack_new()` initializes an embedded resource entry for a specific `enum rdma_restrack_type`.
- `rdma_restrack_add()` and `rdma_restrack_del()` publish and remove entries.
- `rdma_restrack_set_name()` and `rdma_restrack_parent_name()` copy task/kernel ownership metadata.

## Control Flow

The header itself contains no executable control flow beyond declarations. The intended sequence is initialize device roots, initialize each embedded entry with `rdma_restrack_new()`, set owner metadata, add the entry once it is live, then delete it during object teardown and finally clean roots at device removal.

## Dependencies

- `<linux/mutex.h>` is included for broader restrack users, though the root itself contains an XArray and id cursor.
- Public RDMA types such as `struct ib_device`, `struct rdma_restrack_entry`, and `enum rdma_restrack_type` are expected from including contexts and RDMA headers.

## Integration Points

This header is consumed by core RDMA object lifecycle code and the `restrack.c` implementation. It forms the local contract between tracked object constructors/destructors and the per-device tracking database.

## Risks

- The small root abstraction hides synchronization details in the implementation; callers must still follow add/delete lifetime rules.
- `next_id` is per resource type and must only be used with its associated XArray.
- Header declarations do not expose get/put/count helpers defined in `restrack.c`, so consumers must include the public restrack header for those APIs.

## Test/Build Signals

- Build success validates that internal users see consistent prototypes and `struct rdma_restrack_root` layout.
- Runtime validation is indirect through `restrack.c`: resource ids should be allocated, visible, counted, and removed cleanly.
- Device teardown should produce no non-empty XArray warnings after all resources call `rdma_restrack_del()`.
