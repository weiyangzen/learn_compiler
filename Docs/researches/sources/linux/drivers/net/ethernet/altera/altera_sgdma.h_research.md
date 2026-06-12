# Research: sources/linux/drivers/net/ethernet/altera/altera_sgdma.h

## Purpose
`altera_sgdma.h` declares the legacy SGDMA backend interface for the Altera Triple-Speed Ethernet driver.

## Important APIs and Data Structures
The header declares SGDMA reset, IRQ enable/disable/clear helpers, TX buffer submission, TX completion query, RX descriptor submission, RX status query, initialize/uninitialize, and RX start functions. It also declares `sgdma_status(struct altera_tse_private *)`, although this listed source subset does not show an implementation in `altera_sgdma.c`.

## Control Flow
The header has no executable flow. It defines the callable backend surface used by the main TSE driver or operation dispatch code outside this subset.

## Dependencies
Including code must have declarations for `struct altera_tse_private` and `struct tse_buffer`, normally supplied by `altera_tse.h`.

## Integration Points
`altera_sgdma.c` implements nearly all declared functions. The composite Makefile includes the implementation in `altera_tse.o`.

## Risks
The extra `sgdma_status()` declaration is a potential stale prototype if no implementation exists elsewhere in the full driver. Return-value semantics are not documented in the header and must be inferred from implementation and main-driver usage.

## Test and Build Signals
Compile signals include prototype agreement between this header, `altera_sgdma.c`, and main-driver call sites. Link signals should confirm that any call to `sgdma_status()` resolves or that the symbol is unused.
