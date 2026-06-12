# Research: sources/linux/drivers/gpu/host1x/cdma.h

## Purpose
Defines the in-memory CDMA and push-buffer state shared between generic host1x channel code and per-generation hardware implementations.

## Important APIs/data structures
`struct push_buffer`, `struct buffer_timeout`, `enum cdma_event`, and `struct host1x_cdma` are the central data structures. Public helpers include CDMA init/deinit, begin/push/end/update, and sync-queue recovery entry points.

## Control flow
The header models a channel-local circular push buffer plus a sync queue of submitted jobs. Waiters record one pending `cdma_event`, use a completion to sleep, and are awakened when update processing frees slots or empties the queue.

## Dependencies
Includes list, mutex, completion, delayed-work, and kernel integer types; forward-declares syncpoint, job, and timeout/client structures supplied by adjacent host1x headers.

## Integration points
`struct host1x_channel` embeds `struct host1x_cdma`; hardware ops access it through container macros, while `channel_hw.c` emits opcodes through the push helpers.

## Risks
The structure layout encodes lock ownership and lifetime expectations. Misusing `cdma_to_channel()` or calling push helpers without `host1x_cdma_begin()` can corrupt slot accounting.

## Test/build signals
Compile-time users validate the API through `channel.c`, `channel_hw.c`, and `cdma_hw.c`. Runtime validation appears as clean channel release and no `CDMA still running` warnings during teardown.
