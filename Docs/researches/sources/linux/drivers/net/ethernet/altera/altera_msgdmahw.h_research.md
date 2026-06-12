# Research: sources/linux/drivers/net/ethernet/altera/altera_msgdmahw.h

## Purpose
`altera_msgdmahw.h` defines the hardware register and descriptor layout for Altera mSGDMA as used by the Triple-Speed Ethernet driver.

## Important APIs and Data Structures
`struct msgdma_extended_desc` models the extended descriptor fields: read/write low addresses, length, burst/sequence, stride, high addresses, and control. Control macros define channel, SOP/EOP generation, parked reads/writes, end-on-EOP, end-on-length, transfer complete/early/error IRQs, early done, and go.

`struct msgdma_csr` models dispatcher status/control/fill-level/sequence registers. Status and control macros define busy, descriptor/response FIFO state, stopped/resetting/error states, IRQ, reset, stop, global interrupt, and stop-descriptors bits.

`struct msgdma_response` models response FIFO entries with bytes transferred and status. Offset macros `msgdma_respoffs`, `msgdma_csroffs`, and `msgdma_descroffs` are used for MMIO register access.

## Control Flow
There is no runtime flow in the header. The implementation writes descriptor fields and CSR control bits according to these definitions and reads CSR/response fields to report completion and packet status.

## Dependencies
The header depends on standard kernel bit macros and `offsetof` availability through including source context.

## Integration Points
`altera_msgdma.c` is the direct consumer. The main TSE driver provides MMIO windows that correspond to the descriptor, CSR, and response layouts defined here.

## Risks
Descriptor and register layouts are hardware ABI. Incorrect offsets or bit masks can commit malformed descriptors, miss interrupts, or misreport RX status. The header contains helper macros for bit extraction that depend on `GET_BIT_VALUE`, which must be supplied by included utility headers in consumers.

## Test and Build Signals
Build signals include successful compilation of `altera_msgdma.c` using all offset and bit macros. Runtime signals include descriptors committing when `MSGDMA_DESC_CTL_GO` is written, reset bits clearing, fill-level registers matching queue activity, IRQ status clearing, and response length/status matching received frames.
