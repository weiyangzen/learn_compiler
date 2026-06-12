# Research: sources/linux/arch/powerpc/platforms/pseries/papr-platform-dump.c

## Purpose
Implements `/dev/papr-platform-dump`, providing userspace access to multi-part platform dumps identified by dump tags, including explicit invalidation once a complete dump has been read.

## Important APIs/data structures
- Per-handle state: `struct ibm_platform_dump_params`.
- Global in-progress tracking: `platform_dump_list` protected by `platform_dump_list_mutex`.
- RTAS helper: `rtas_ibm_platform_dump()`.
- Handle ops: `papr_platform_dump_handle_read()`, `papr_platform_dump_handle_release()`, `papr_platform_dump_invalidate_ioctl()`.
- Device ops: `papr_platform_dump_create_handle()`, `papr_platform_dump_dev_ioctl()`.

## Control flow
- Init checks that the `ibm,platform-dump` RTAS function exists and registers a misc device.
- `PAPR_PLATFORM_DUMP_IOC_CREATE_HANDLE` allocates per-dump state, rejects duplicate concurrent retrieval of the same dump tag, allocates a 4K work area, and returns an anon-inode FD.
- Reads on that FD repeatedly call `rtas_ibm_platform_dump()` with the evolving sequence values until firmware reports `RTAS_IBM_PLATFORM_DUMP_COMPLETE`.
- When completion is reached, a subsequent read returns `0` and the handle expects userspace to issue `PAPR_PLATFORM_DUMP_IOC_INVALIDATE`.
- Invalidate verifies the dump tag matches the handle and that retrieval is complete, then makes the final RTAS call with a null buffer to let firmware discard the dump.
- Release frees the work area and removes the dump from the in-progress list.

## Dependencies
- RTAS `ibm,platform-dump` and RTAS work-area helpers.
- Miscdevice and anon-inode file support.
- UAPI `papr-platform-dump.h`.

## Integration points
- Exposes a two-stage userspace protocol: create-handle on the misc device, then read/invalidate on the returned FD.
- Uses its own per-dump concurrency policy rather than the generic blob sequence helper because platform dumps stream data incrementally and require explicit invalidation.

## Risks
- Duplicate dump-tag suppression is global and in-memory only; if release is skipped or delayed, future retrieval attempts for the same tag fail with `-EALREADY`.
- Firmware requires an explicit invalidate call after the final read; failing to do so can leave dumps resident in the hypervisor.
- The implementation assumes the returned byte count never exceeds the work-area size and warns/fails otherwise.

## Test/build signals
- Device registration depends on firmware support.
- Runtime logs include per-dump initiation, invalidation misuse, and unexpected firmware statuses.
