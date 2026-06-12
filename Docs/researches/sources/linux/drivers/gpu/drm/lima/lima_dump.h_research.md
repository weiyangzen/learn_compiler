# Research: sources/linux/drivers/gpu/drm/lima/lima_dump.h

## Purpose
This header defines the binary error-dump format exported by Lima when GPU tasks fail.

## Important APIs/Data Structures
It defines dump version and magic constants, task type ids for GP and PP, chunk type ids for frame, buffer, process name, and process id, plus packed structures `lima_dump_head`, `lima_dump_task`, `lima_dump_chunk`, `lima_dump_chunk_buffer`, and `lima_dump_chunk_pid`.

## Control Flow
There is no code flow in the header. Scheduler/error handling code records dump structures, and `lima_drv.c` exposes the accumulated binary stream via the device sysfs `error` bin attribute.

## Dependencies
It depends on fixed-width Linux integer types and binary layout stability for userspace decoders.

## Integration Points
`lima_device.h` embeds `struct lima_dump_head` and an error task list. `lima_drv.c` reads/writes the dump stream. Scheduler code outside this file set is expected to populate task chunks.

## Risks
Packed binary ABI changes would break userspace dump parsers. Dump size accounting must match concatenated task data, and unbounded retention is controlled separately by module parameters.

## Test/Build Signals
Build validates structure references in driver code. Runtime signals include readable `/sys/.../error` content after task failure and successful clearing by writing to the bin attribute.
