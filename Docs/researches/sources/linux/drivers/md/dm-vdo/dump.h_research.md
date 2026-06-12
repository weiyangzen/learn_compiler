# Research: sources/linux/drivers/md/dm-vdo/dump.h

## Purpose

`dump.h` exposes the small diagnostic dump interface used by the VDO target and pool-dumping code. It intentionally keeps dump implementation details private to `dump.c`.

## Important APIs and Data Structures

- `vdo_dump(struct vdo *vdo, unsigned int argc, char *const *argv, const char *why)` parses dump option strings and logs selected diagnostics.
- `vdo_dump_all(struct vdo *vdo, const char *why)` logs every dump category known by `dump.c`.
- `dump_data_vio(void *data)` formats one `data_vio` for pool or buffer dumping.
- The header includes `types.h`, which supplies the forward declarations and typedef context needed for `struct vdo`.

## Control Flow

The target message path calls `vdo_dump()` when it receives a `dump` dmsetup message. The target destructor can call `vdo_dump_all()` when `dump-on-shutdown` was requested. Pool diagnostics call `dump_data_vio()` for each VIO object being reported.

## Dependencies

The header depends only on VDO type declarations. Implementations in `dump.c` add dependencies on data VIOs, dedupe, work queues, memory reporting, logging, and wait queues.

## Integration Points

- `dm-vdo-target.c` includes this header for dmsetup dump messages and shutdown dumps.
- Data VIO pool or buffer-dump code can use `dump_data_vio()` as a callback without including `dump.c` internals.
- The dump implementation calls into `dedupe.c` for hash-zone diagnostics, so this header is part of the diagnostic boundary between target control and subsystem-specific dumping.

## Risks

- The API does not express locking or quiescence requirements. Callers need to understand that dumps are diagnostic snapshots and may race with live I/O state.
- `dump_data_vio()` accepts `void *`, so type correctness is by convention.
- The header provides no option enumeration; callers pass raw argv strings to `vdo_dump()`, binding user-visible option behavior to `dump.c`.

## Test/Build Signals

- Build should verify all prototypes match their definitions in `dump.c` and all call sites.
- Smoke tests should exercise `vdo_dump()` through the dmsetup message path and `vdo_dump_all()` through shutdown diagnostics.
- Callback tests should confirm `dump_data_vio()` can be passed to the data VIO pool dumping implementation without casts that hide signature mismatches.
