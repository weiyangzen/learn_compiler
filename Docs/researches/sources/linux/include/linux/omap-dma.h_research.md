# Research: sources/linux/include/linux/omap-dma.h

## Purpose
Defines legacy TI OMAP DMA channel constants, request IDs, port/element modes, and public helper APIs for OMAP DMA users.

## Important APIs/data structures
The header contains many `OMAP_DMA_*` request, sync, burst, color, addressing, interrupt, and channel-mode constants plus structures and APIs for configuring channels, linking, starting/stopping transfers, LCD DMA paths, and querying status.

## Control flow
Legacy clients request/configure a DMA channel, set source/destination parameters and sync mode, optionally link channels or configure LCD DMA, start the transfer, handle callbacks/interrupt status, and free the channel.

## Dependencies
Depends on architecture/platform DMA implementation, OMAP-specific request numbering, and legacy DMA controller register semantics.

## Integration points
Integrates older OMAP peripheral drivers with the OMAP DMA engine and board-specific DMA request wiring.

## Risks
Request numbers and mode flags are SoC-specific; wrong constants can drive the wrong peripheral or corrupt memory. Legacy APIs may coexist uneasily with DMAengine conversions.

## Test/build signals
Build signals are OMAP platform drivers compiling against the constants/prototypes. Runtime signals include successful channel allocation, expected transfer completion callbacks, and no DMA error interrupts.
