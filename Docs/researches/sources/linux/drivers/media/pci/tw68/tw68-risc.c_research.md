# Research: sources/linux/drivers/media/pci/tw68/tw68-risc.c

## Purpose
`tw68-risc.c` builds small DMA controller programs that tell TW68 hardware how to write captured fields/lines into scatter-gather vb2 buffers.

## Important APIs/data structures
The public function is `tw68_risc_buffer()`. It fills `struct tw68_buf` fields `cpu`, `dma`, `size`, and `jmp` with a coherent command buffer. The internal `tw68_risc_field()` emits field syncs, line-start writes, inline continuation writes for scatterlist splits, and optional startup jumps.

## Control flow
`tw68_risc_buffer()` counts whether top and/or bottom fields are needed, estimates worst-case instruction memory, allocates coherent DMA memory, emits top and bottom field programs by calling `tw68_risc_field()`, stores the final jump pointer, patches the initial jump target to skip the no-op jump, and checks for overflow. `tw68_risc_field()` walks the scatterlist, adjusts offsets across segments, emits one or more write instructions per scanline, and accounts for line padding.

## Dependencies
This file depends on `tw68.h` for `struct tw68_buf`, `UNSET`, and register/opcode definitions from `tw68-reg.h`. It uses DMA coherent allocation and scatterlist DMA address/length helpers through included kernel headers.

## Integration points
`tw68_buf_prepare()` in `tw68-video.c` calls `tw68_risc_buffer()` with offsets appropriate to top, bottom, sequential, or interlaced fields. `tw68_buf_queue()` later patches `buf->jmp` to chain buffers atomically for hardware execution.

## Risks
The instruction memory estimate must remain conservative; an overflow triggers `BUG_ON()`. Scatterlist walking assumes valid DMA-mapped segments and enough entries for the requested image size. Padding and split-line logic must preserve correct offsets or captured images will be corrupted. The disabled debug decoder references a `struct tw68_core` type that is not part of this subset, so it should remain disabled unless updated.

## Test/build signals
Build validation is linkage into `tw68.o`. Runtime signals include successful buffer preparation for all supported V4L2 field modes, no BUG_ON during large/scattered buffers, continuous buffer completion interrupts, and correctly ordered fields in captured frames.
