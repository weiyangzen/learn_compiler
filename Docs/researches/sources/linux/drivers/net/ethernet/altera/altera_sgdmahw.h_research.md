# Research: sources/linux/drivers/net/ethernet/altera/altera_sgdmahw.h

## Purpose
`altera_sgdmahw.h` defines legacy SGDMA descriptor and CSR layouts for the Altera Triple-Speed Ethernet driver.

## Important APIs and Data Structures
`struct sgdma_descrip` is a packed hardware descriptor with read/write addresses, next descriptor pointer, byte count, burst fields, bytes transferred, status, and control. Status bits report generic, length, CRC, truncation, PHY, collision, and EOP conditions. Control bits request EOP, fixed read/write, and hardware ownership.

`struct sgdma_csr` defines status, control, and next descriptor registers with reserved padding. Status bits report error, EOP, descriptor complete, chain complete, and busy. Control bits enable interrupt modes, start, stop-on-error, max descriptor interrupt, reset, clear-owned-by-hardware, polling, and clear-interrupt behavior.

Offset helpers `sgdma_csroffs()` and `sgdma_descroffs()` allow implementation code to access fields through MMIO helper functions.

## Control Flow
There is no runtime flow in this header. The SGDMA implementation programs descriptors, sets hardware-owned/control bits, writes next descriptor physical addresses to CSR, starts DMA, and interprets status/bytes fields using these definitions.

## Dependencies
The header depends on kernel bit macros, `offsetof`, and fixed-width integer types supplied by including context.

## Integration Points
`altera_sgdma.c` directly consumes the descriptor layout, status/control masks, and offset macros. The main TSE driver provides descriptor memory sized according to `SGDMA_DESC_LEN`.

## Risks
The packed descriptor layout is a DMA-visible ABI. Any mismatch in field order, size, packing, or bit meaning can break packet transfer. Control and status fields are byte-sized in the descriptor but accessed through helper functions with explicit widths, so callers must preserve access sizes.

## Test and Build Signals
Build signals include successful compilation of `altera_sgdma.c`. Runtime signals include descriptor ownership transitions, CSR busy/EOP behavior matching packet flow, valid bytes-transferred values, and correct reporting of RX errors such as CRC or length faults.
