# Research: sources/linux/drivers/s390/cio/vfio_ccw_async.c

## Purpose
`vfio_ccw_async.c` implements the VFIO-CCW async command device region. Userspace reads and writes a `ccw_cmd_region`; writes trigger an asynchronous VFIO-CCW FSM request.

## Important APIs and Data Structures
- Provides `vfio_ccw_register_async_dev_regions(struct vfio_ccw_private *private)`.
- Defines `vfio_ccw_async_region_ops` with read, write, and release callbacks.
- Uses `struct ccw_cmd_region`, `struct vfio_ccw_private`, `struct vfio_ccw_region`, and `private->io_mutex`.

## Control Flow
- Read validates offset/count, locks `io_mutex`, copies region bytes to userspace, and returns count or fault.
- Write validates bounds, uses `mutex_trylock()` to avoid blocking concurrent I/O, copies userspace data into the region, triggers `vfio_ccw_fsm_event(..., VFIO_CCW_EVENT_ASYNC_REQ)`, and returns either region `ret_code` or count.
- Release is currently empty because region storage is owned by the VFIO-CCW region framework/private data.

## Dependencies
- Depends on Linux VFIO APIs, user-copy helpers, VFIO-CCW private structures, and the VFIO-CCW FSM.

## Integration Points
- Registered as `VFIO_REGION_SUBTYPE_CCW_ASYNC_CMD` with read/write flags.
- Userspace VFIO device emulation uses this region to submit async CCW requests and retrieve command-region status.

## Risks
- Write uses trylock and returns `-EAGAIN` on contention; userspace must retry.
- Returning `region->ret_code` after FSM processing couples the region ABI to immediate FSM result storage.
- Bounds checking uses `pos + count`; overflow is unlikely with `loff_t`/size_t but worth keeping in mind for region APIs.

## Test/Build Signals
- Build requires VFIO-CCW private declarations and region subtype constants.
- Runtime tests should cover valid/invalid partial reads and writes, user-copy faults, concurrent write `-EAGAIN`, FSM event triggering, and nonzero `ret_code` propagation.
