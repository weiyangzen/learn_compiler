# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chid.h

## Purpose
This header defines the FIFO CHID allocator structure and API declarations.

## Important APIs and Data Structures
`struct nvkm_chid` contains a refcount, ID count/mask, event object, data pointer array, spinlock, and flexible `used` bitmap. It declares create/ref/unref/get/put functions.

## Control Flow
There is no executable logic. The structure fields describe allocator state consumed by `chid.c`, channel lookup paths, and event notification paths.

## Dependencies
The header includes `<core/event.h>` for the embedded `nvkm_event`.

## Integration Points
Runlists, channels, and channel groups store pointers to `nvkm_chid` instances. Generation constructors choose allocator size and reserved ranges.

## Risks
The `mask` field assumes power-of-two-like usage in some callers; generation-specific sizes should be chosen carefully. The flexible array allocation must match the requested ID count.

## Test and Build Signals
Build success and correct ID allocation behavior in FIFO channel/group paths are the practical signals.
