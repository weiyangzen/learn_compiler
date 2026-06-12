# Research: sources/linux/drivers/s390/cio/vfio_ccw_drv.c

## Purpose
`vfio_ccw_drv.c` is the CSS-side vfio-ccw driver. It binds non-QDIO I/O subchannels, creates the mediated-device parent, handles subchannel interrupts and events, manages channel-path changes, initializes module-global caches/workqueue/debug areas, and registers the CSS and mdev drivers.

## Important APIs/Data Structures
Global objects include `vfio_ccw_work_q`, region kmem caches, and s390 debug IDs. Key functions are `vfio_ccw_sch_quiesce()`, `vfio_ccw_sch_io_todo()`, `vfio_ccw_crw_todo()`, CSS callbacks `vfio_ccw_sch_probe()`, `vfio_ccw_sch_remove()`, `vfio_ccw_sch_irq()`, `vfio_ccw_sch_event()`, and channel-path callback `vfio_ccw_chp_event()`.

## Control Flow
Probe rejects QDIO subchannels, allocates a `vfio_ccw_parent`, registers a parent device, and registers one mdev type. Interrupts call the FSM with `VFIO_CCW_EVENT_INTERRUPT`; deferred I/O work copies the IRB into the userspace-visible I/O region, updates guest CPA, frees completed channel programs, and signals the I/O eventfd. CRW work signals pending channel report words. Module init sets up debug, workqueue, usercopy-safe region caches, mdev registration, ISC registration, and CSS driver registration.

## Dependencies
The file depends on CSS/CIO helpers, `mdev`, eventfd signaling, s390 ISC/debug support, and local `vfio_ccw_private.h`, `chp.h`, `css.h`, and `ioasm.h`.

## Integration Points
It connects physical subchannels to `vfio_ccw_ops.c` through `vfio_ccw_mdev_driver`, to the FSM through `vfio_ccw_fsm_event()`, and to channel-program translation through completion cleanup.

## Risks
Quiesce loops around cancel/halt/clear and subchannel disable; lock dropping around completions and workqueue flushing must remain balanced. CRW allocation can fail and deliberately drops events. CSS removal and shutdown must avoid stale driver data.

## Test/Build Signals
Signals include module load/unload, `/sys` mdev parent creation for non-QDIO subchannels, successful interrupt eventfd delivery, CRW event delivery on path changes, and clean cache/workqueue destruction on exit.
