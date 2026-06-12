# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-mem.h

## Purpose
This header declares the DELTA DMA allocation helper interface.

## Important APIs/data structures
It exposes `hw_alloc(struct delta_ctx *ctx, u32 size, const char *name, struct delta_buf *buf)` and `hw_free(struct delta_ctx *ctx, struct delta_buf *buf)`.

## Control flow
There is no executable flow. Callers allocate firmware-visible memory with `hw_alloc`, use the filled `delta_buf`, and later release it with `hw_free`.

## Dependencies
The declarations require `struct delta_ctx` and `struct delta_buf` from `delta.h`. The implementation is in `delta-mem.c`.

## Integration points
`delta-ipc.c` includes this header to manage the shared IPC buffer. Codec backends can include it for additional hardware buffers if needed.

## Risks
The API does not encode ownership or null checks in the type system. Callers must pair allocations and frees and avoid using descriptors after free.

## Test/build signals
Compile/link success validates the interface. Runtime signals are successful DMA buffer allocation and release during decoder open/close and error cleanup.
