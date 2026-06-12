# Research: sources/linux/include/linux/dm-kcopyd.h

## Purpose
This header declares DM kcopyd, a kernel copy/zero service for device-mapper targets that need background block copying with throttling and completion callbacks.

## Important APIs/Data Structures
`DM_KCOPYD_MAX_REGIONS` limits write destinations. Flags include `DM_KCOPYD_IGNORE_ERROR` and `DM_KCOPYD_WRITE_SEQ`. `struct dm_kcopyd_throttle` stores a throttle percentage. A `struct dm_kcopyd_client` owns copy jobs. `dm_kcopyd_notify_fn` reports read and write errors plus user context.

## Control Flow
Targets create a client, submit copy jobs with a source `dm_io_region`, destination regions, flags, callback, and context, or submit zeroing jobs with `dm_kcopyd_zero()`. Jobs run asynchronously and finish through the notify callback; clients can flush outstanding work or be destroyed.

## Dependencies
It depends on `dm-io` region descriptors, module parameters for throttle declaration, and workqueue-backed implementation code.

## Integration Points
It is used by snapshot, mirror, cache, and migration-style DM targets that need reliable background movement of block ranges.

## Risks
Callers must preserve context until callbacks complete. Ignoring errors can be appropriate for some regions but dangerous for metadata. Throttle settings affect latency and recovery speed.

## Test/Build Signals
Signals include copy and zero job completion, multi-destination error bit handling, throttle parameter behavior, client flush during target suspend, and destroy with no outstanding callbacks.
