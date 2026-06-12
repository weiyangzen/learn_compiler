# Research: sources/linux/drivers/dma/xilinx/xdma-regs.h

## Purpose
This header defines the AMD/Xilinx XDMA register space, descriptor format, bitfields, and layout constants used by `xilinx/xdma.c`. It is the low-level hardware contract for channel discovery, scatter-gather descriptor construction, and interrupt vector programming.

## Important APIs/data structures
- `struct xdma_hw_desc`: little-endian hardware descriptor containing `control`, `bytes`, `src_addr`, `dst_addr`, and `next_desc`.
- Descriptor sizing and packing constants:
  - `XDMA_DESC_ADJACENT`, `XDMA_DESC_BLOCK_NUM`, `XDMA_DESC_BLEN_MAX`
  - `XDMA_DESC_CONTROL(...)`, `XDMA_DESC_CONTROL_LAST`, `XDMA_DESC_CONTROL_CYCLIC`
- Channel register offsets and bitfields:
  - `XDMA_CHAN_CONTROL`, `XDMA_CHAN_STATUS`, `XDMA_CHAN_COMPLETED_DESC`
  - `CHAN_CTRL_START`, `XDMA_CHAN_ERROR_MASK`, `CHAN_IM_ALL`
- SGDMA registers for programming the descriptor fetch engine.
- IRQ register offsets for channel and user interrupt enable/request/vector tables.

## Control flow
This file does not execute logic, but it defines the values that drive all key XDMA control flow:
- Channel probing reads `XDMA_CHAN_IDENTIFIER` and validates with `XDMA_CHAN_CHECK_TARGET()`.
- Transfer startup programs the SGDMA descriptor base through `XDMA_SGDMA_DESC_LO/HI/ADJ`.
- Runtime interrupt handling interprets `XDMA_CHAN_STATUS_RC`, `XDMA_CHAN_COMPLETED_DESC`, and global IRQ vector registers using masks defined here.
- Descriptor allocation/linking uses the `XDMA_DESC_CONTROL*` macros to mark intermediate, last, and cyclic entries.

## Dependencies
- Linux bitfield helpers such as `FIELD_PREP()` and `GENMASK()`.
- Page size for `XDMA_DESC_BLEN_MAX`.
- Consumer implementation in `xdma.c`.

## Integration points
- Shared exclusively with the XDMA driver implementation in this subset.
- Encodes both DMA channel-level and device-level IRQ register layout, including user interrupt support exported by `xdma.c`.

## Risks
- Descriptor words are explicitly required to be little-endian; any caller that forgets `cpu_to_le32()`/`cpu_to_le64()` will misprogram hardware.
- `XDMA_DESC_BLEN_MAX` and adjacency limits strongly constrain how prep code must fragment transfers.
- Channel target validation (`H2C` versus `C2H`) depends on exact identifier encoding; if hardware revisions changed that format, probing would silently fail channels.

## Test/build signals
- Build signal: this header is a prerequisite for `xdma.c`; compile errors here would block `CONFIG_XILINX_XDMA`.
- Functional signal: most runtime XDMA failures around bad descriptor chaining, invalid IRQ setup, or wrong channel direction trace back to constants defined in this file.
