# Research: sources/linux/drivers/video/fbdev/nvidia/nv_local.h

## Purpose
`nv_local.h` centralizes machine- and environment-specific access macros for the NVIDIA fbdev code. It wraps raw MMIO register access, VGA-over-MMIO access, DMA command buffer emission, FIFO GET/PUT handling, and endian-sensitive bitmap bit reversal.

## Important APIs/Data Structures
Core macros include `NV_WR08/16/32`, `NV_RD08/16/32`, `VGA_WR08`, `VGA_RD08`, `NVDmaNext`, `NVDmaStart`, `WRITE_PUT`, `READ_GET`, `_NV_FENCE()`, and `reverse_order()`. The macros operate primarily on `struct nvidia_par` fields such as `dmaBase`, `dmaCurrent`, `dmaFree`, `FIFO`, and `FbStart`.

## Control Flow
There are no functions, but the macros impose control behavior. `NVDmaStart` checks available DMA space, calls `NVDmaWait()` when needed, writes a method header, and decrements free space. `WRITE_PUT` performs an architecture-specific fence, reads from framebuffer memory, writes the FIFO PUT register, and issues a memory barrier. On little-endian systems, `reverse_order()` bit-reverses four bytes for monochrome image data.

## Dependencies
The header depends on low-level I/O primitives, memory barriers, optional x86 port I/O for fencing, and `<linux/bitrev.h>` for little-endian bit reversal. It assumes `NVDmaWait()` is visible in the translation unit using `NVDmaStart`, which is true for `nv_accel.c`.

## Integration Points
Every NVIDIA source file that touches registers includes this header. `nv_accel.c` uses the DMA macros heavily; setup and hardware files use MMIO macros for register programming; cursor and EDID paths depend on the VGA MMIO helpers.

## Risks
The macros evaluate arguments directly and are not type-safe. Raw MMIO access bypasses endian-converting helpers, so correctness depends on hardware and architecture assumptions plus explicit big-endian handling elsewhere. `NVDmaStart` expands to a block and calls an externally defined helper, making include order and scope important.

## Test/Build Signals
Build tests must compile all consumers because the header has no standalone unit. Runtime signals are indirect: working register programming, stable DMA command submission, correct monochrome glyph orientation, and absence of FIFO synchronization lockups.
