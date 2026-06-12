# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-mem.h

## Purpose
This header defines the HVA private DMA buffer descriptor and declares allocation helpers.

## Important APIs/data structures
`struct hva_buffer` stores `size`, `vaddr`, `paddr`, and `name`. The declared APIs are `hva_mem_alloc(struct hva_ctx *ctx, u32 size, const char *name, struct hva_buffer **buf)` and `hva_mem_free(struct hva_ctx *ctx, struct hva_buffer *buf)`.

## Control flow
There is no executable flow. Encoder code requests a named DMA buffer, receives a descriptor, uses it in hardware task setup, and releases it with `hva_mem_free`.

## Dependencies
The header uses kernel `u32` and `dma_addr_t` types and refers to `struct hva_ctx`. The implementation is `hva-mem.c`.

## Integration points
`hva-hw.h` includes this header, and H.264 encoder code uses the buffer descriptor for hardware-visible working memory.

## Risks
The descriptor is intentionally simple and has no ownership tracking. Callers must avoid null, stale, or double-freed buffers and must preserve sizes used for DMA free.

## Test/build signals
Compilation validates type visibility. Runtime validation is successful allocation/free around encoder open/close and correct DMA address use in submitted HVA tasks.
