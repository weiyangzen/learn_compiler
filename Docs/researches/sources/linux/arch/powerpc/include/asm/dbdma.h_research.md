# Research: sources/linux/arch/powerpc/include/asm/dbdma.h

## Purpose
Defines the Apple descriptor-based DMA register layout, descriptor format, control bits, and reset/stop helper macros used on Power Macintosh hardware.

## Important APIs/data structures
`struct dbdma_regs` describes the controller register block. `struct dbdma_cmd` is the little-endian command descriptor. Command, key, interrupt, branch, and wait field macros (`OUTPUT_MORE`, `KEY_STREAM0`, `INTR_ALWAYS`, `BR_ALWAYS`, `WAIT_*`) encode descriptor semantics. `DBDMA_ALIGN()`, `DBDMA_DO_STOP()`, and `DBDMA_DO_RESET()` are the operational helpers.

## Control flow
Drivers build command lists from `dbdma_cmd` entries, write controller registers, and use the stop/reset macros to quiesce hardware by polling status bits until `ACTIVE`, `FLUSH`, or `RUN` clear.

## Dependencies
Kernel-only header; I/O accessor primitives such as `out_le32()` and `in_le32()` are expected from includers.

## Integration points
Used by legacy Power Macintosh audio/storage/network drivers wired to DBDMA engines.

## Risks
All controller and descriptor fields are explicitly little-endian, which is easy to mishandle on a big-endian architecture. The busy-wait reset macros also assume the hardware eventually clears status bits.

## Test/build signals
Build signals come from DBDMA-using drivers. Runtime confidence comes from stable DMA transfers and successful controller stop/reset sequences on affected Macs.
