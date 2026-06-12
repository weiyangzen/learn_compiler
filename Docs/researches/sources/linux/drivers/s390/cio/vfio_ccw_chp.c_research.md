# Research: sources/linux/drivers/s390/cio/vfio_ccw_chp.c

## Purpose
`vfio_ccw_chp.c` implements VFIO-CCW channel-path status regions: a read-only SCHIB region and a read-only CRW region for channel report words queued for userspace.

## Important APIs and Data Structures
- Provides `vfio_ccw_register_schib_dev_regions()` and `vfio_ccw_register_crw_dev_regions()`.
- Defines region ops for SCHIB and CRW read/write/release.
- Uses `struct ccw_schib_region`, `struct ccw_crw_region`, `struct vfio_ccw_crw`, `private->crw`, `private->crw_trigger`, and `private->io_mutex`.

## Control Flow
- SCHIB read validates bounds, locks I/O, refreshes the subchannel with `cio_update_schib()`, copies `sch->schib` into the region, copies requested bytes to userspace, and unlocks.
- SCHIB write always returns `-EINVAL`.
- CRW read pops the first queued CRW if present, locks I/O, copies it into the region, copies bytes to userspace, clears the region CRW, unlocks, frees the popped entry, and signals the eventfd if more CRWs remain.
- CRW write always returns `-EINVAL`.

## Dependencies
- Depends on VFIO-CCW private structures, Linux VFIO APIs, user-copy helpers, list handling, eventfd signaling, and CIO SCHIB refresh.

## Integration Points
- Registered regions expose channel-path/subchannel status to VFIO userspace.
- CRW queue production elsewhere in VFIO-CCW is consumed here one entry per read.
- Eventfd signaling lets userspace know additional CRWs are pending.

## Risks
- CRW list operations occur outside `io_mutex` for pop/empty checks in this file; correctness depends on the broader VFIO-CCW locking contract.
- SCHIB reads can fail with `-ENODEV` if the subchannel cannot be refreshed.
- Regions are read-only by design; userspace write attempts must be handled as ABI errors.

## Test/Build Signals
- Build requires VFIO region subtype constants and VFIO-CCW private types.
- Runtime tests should cover SCHIB refresh success/failure, partial reads, write rejection, empty CRW reads, queued CRW pop/free, multiple CRW eventfd retrigger, and user-copy faults.
