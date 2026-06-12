# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_counters.c

## Purpose

`uverbs_std_types_counters.c` implements the uverbs counters object. It provides create, read, and destroy methods for provider-backed `ib_counters`, allowing userspace to allocate a counters object and retrieve counter values into a user buffer.

## Important APIs and Data Structures

The important handlers are `UVERBS_METHOD_COUNTERS_CREATE` and `UVERBS_METHOD_COUNTERS_READ`; destruction uses the standard destroy method plus `uverbs_free_counters()`. The object declaration binds `UVERBS_OBJECT_COUNTERS` to an IDR allocation type.

Key structures include `ib_counters`, `ib_counters_read_attr`, and the uverbs attributes for counter handle, read buffer, and read flags. The read flags path uses `uverbs_get_flags32()` with `IB_UVERBS_READ_COUNTERS_PREFER_CACHED` as the only allowed bit.

## Control Flow

Create checks that the provider has `create_counters`, allocates a driver-sized `ib_counters`, initializes device, uobject, and use count fields, stores the object in the uobject, and calls the provider. If the provider fails, the object memory is freed.

Read checks for `read_counters`, requires the counters use count to be nonzero, validates flags, computes the number of `u64` counters from the user output buffer length, allocates a kernel buffer for the values, calls the provider, and copies the resulting values back through `uverbs_copy_to()`.

Destroy rejects counters with a nonzero use count, calls `destroy_counters`, and frees the counters object on success.

## Dependencies

The file depends on `rdma_core.h`, `uverbs.h`, and `rdma/uverbs_std_types.h`. It relies on provider ops `create_counters`, `read_counters`, and `destroy_counters`, plus uverbs bundle allocation and copy helpers.

## Integration Points

`uverbs_def_obj_counters[]` is included in the core uAPI by `uverbs_uapi.c`. Other RDMA objects or provider features can hold references to counters by incrementing `ib_counters.usecnt`; that use count governs whether userspace destroy is allowed.

## Risks

The read path has size-sensitive behavior because the user buffer length determines `ncounters`. It must avoid overflow in `array_size()`, copy only the requested count, and mark output correctly. The create definition only gates on `destroy_counters`, while the create handler still checks `create_counters`; unsupported combinations must return cleanly. Destroying counters while attached users remain is prevented by `usecnt`.

## Test and Build Signals

Tests should cover provider support and no-support cases, create/read/destroy, zero-length or unaligned read buffers, cached-read flags, busy destroy, and provider read failures. Build signals include object declaration consistency and successful linking of provider ops and uverbs flag helpers.
