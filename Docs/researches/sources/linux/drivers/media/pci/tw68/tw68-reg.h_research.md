# Research: sources/linux/drivers/media/pci/tw68/tw68-reg.h

## Purpose
`tw68-reg.h` defines the TW68xx register offsets, interrupt bits, serial/I2C-style bus bits, RISC DMA instruction opcodes, video-standard constants, and pixel color-format encodings.

## Important APIs/data structures
This is a macro-only header. Important groups include DMA/FIFO registers (`TW68_DMAC`, `TW68_DMAP_SA`, `TW68_DMAP_EN`, `TW68_FIFO_EN`), interrupt bits (`TW68_DMAPI`, `TW68_DMAPERR`, `TW68_FFOF`, `TW68_VLOCK`, `TW68_HLOCK`), decoder/scaler controls (`TW68_CROP_HI`, `TW68_VDELAY_LO`, `TW68_SCALE_HI`, `TW68_SDT`), RISC opcodes (`RISC_JUMP`, `RISC_SYNCO`, `RISC_SYNCE`, `RISC_LINESTART`, `RISC_INLINE`), and `ColorFormat*` values used when starting DMA.

## Control flow
The header has no direct control flow. Its constants drive register programming in `tw68-core.c` and `tw68-video.c`, and DMA program generation in `tw68-risc.c`.

## Dependencies
It is self-contained apart from standard preprocessor support and is included by `tw68.h`.

## Integration points
`tw68.h` MMIO helper macros use these offsets. Video format selection maps V4L2 pixel formats to `ColorFormat*` values. The RISC builder emits the RISC opcodes defined here, and the IRQ handler masks status with the interrupt bits defined here.

## Risks
Incorrect register offsets or bit encodings can corrupt DMA, mis-detect video standards, or break color packing. RISC opcodes are written into coherent DMA memory for hardware execution, so endian conversion and instruction size assumptions must remain aligned with this map.

## Test/build signals
Compile-time signals are successful inclusion by all TW68 files. Runtime validation includes correct interrupt status decoding, stable DMA/FIFO control, expected pixel formats, and working crop/scale/norm programming.
