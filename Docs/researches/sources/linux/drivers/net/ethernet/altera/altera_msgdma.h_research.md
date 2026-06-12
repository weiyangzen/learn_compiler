# Research: sources/linux/drivers/net/ethernet/altera/altera_msgdma.h

## Purpose
`altera_msgdma.h` declares the mSGDMA backend interface used by the Altera TSE main driver.

## Important APIs and Data Structures
The header declares reset, IRQ enable/disable/clear, TX buffer submission, TX completion query, RX descriptor submission, RX status query, initialize, uninitialize, and start-RX functions. All functions operate on `struct altera_tse_private`, with TX/RX descriptor submission using `struct tse_buffer`.

## Control Flow
The header has no executable control flow. It defines the callable surface that the main driver can use through direct calls or a DMA operation table.

## Dependencies
The types `struct altera_tse_private` and `struct tse_buffer` must be visible to including source files, normally through `altera_tse.h` before or alongside this header.

## Integration Points
`altera_msgdma.c` implements these declarations. The composite Makefile builds it into `altera_tse.o`, and the main TSE driver outside this subset selects when to call these functions.

## Risks
The function signatures mirror the SGDMA header closely; mismatches between backend behavior and the main driver's expectations can be compile-clean but runtime-broken. The header does not document return semantics, so callers rely on implementation knowledge such as `msgdma_tx_buffer()` returning zero for pending completion.

## Test and Build Signals
Build signals include no prototype mismatches between this header and `altera_msgdma.c`, and successful inclusion from the main TSE code. Runtime validation comes indirectly from exercising the mSGDMA backend.
