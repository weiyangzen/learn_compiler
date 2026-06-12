# Research: sources/linux/arch/powerpc/platforms/cell/spufs/spu_utils.h

## Purpose
- Supplies shared SPU-side helper types and inline procedures used by both save and restore microprograms.
- Encodes common DMA list construction and synchronization steps from the architectural context-switch sequence.

## Important APIs/Data Structures
- `addr64`: split 64-bit effective address union.
- `spu_reg128v`: union view over a 128-bit register spill slot.
- `struct dma_list_elem dma_list[15]` and external `regs_spill[]`.
- Offset macros `LSCSA_BYTE_OFFSET()` and `LSCSA_QW_OFFSET()`.
- Inline helpers `set_event_mask()`, `set_tag_mask()`, `build_dma_list()`, `enqueue_putllc()`, `set_tag_update()`, `read_tag_status()`, and `read_llar_status()`.

## Control Flow
- The helpers mostly write architecturally prescribed channel values in the exact order needed by the save/restore code.
- `build_dma_list()` patches the low effective addresses for 15 contiguous 16 KiB DMA chunks covering the upper 240 KiB of local store.

## Dependencies
- SPU-target header; depends on `struct spu_lscsa` layout and SPU channel intrinsics/macros.

## Integration Points
- Included by both `spu_save.c` and `spu_restore.c`.
- The generated binaries embedded through `spufs/Makefile` share these exact helpers, ensuring symmetric save/restore sequencing.

## Risks
- The offset macros are tightly coupled to `struct spu_lscsa`; any CSA layout change requires this header to remain synchronized.
- Global `dma_list` and external `regs_spill` make assumptions about single-program ownership within each embedded payload.

## Test/Build Signals
- Not a standalone compilation unit, but any SPU-side save/restore build failure usually points here or the paired C files.
- Successful generation of both dump headers implies these helpers compiled correctly under the SPU toolchain.
