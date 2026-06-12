# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac_dma.h

## Purpose
This header defines the shared pre-DWMAC4 DMA register map, status and interrupt masks, channel address helpers, AXI bus fields, register dump sizes, and prototypes for common DMA helper functions used by DWMAC100 and DWMAC1000 implementations.

## Important APIs/Data Structures
Definitions include `DMA_BUS_MODE`, poll-demand, descriptor base, status, control, interrupt-enable, missed-frame, RX watchdog, AXI bus, current buffer, and hardware-feature registers. It defines normal/abnormal interrupt masks, RX/TX masks, start/stop bits, software reset, channel base address helpers, register-count constants, and prototypes for DMA start/stop, IRQ enable/disable, interrupt handling, reset, and poll-demand helpers.

## Control Flow
The only inline control is `dma_chan_base_addr()`, which calculates per-channel CSR offsets by adding `DMA_CHAN_BASE_OFFSET * chan` to a base register. The rest of the header supplies constants used by shared helper implementations and generation-specific DMA ops.

## Dependencies
It depends on Linux bit macros and stmmac types such as `struct stmmac_priv` and `struct stmmac_extra_stats` in consumers. It is implemented by `dwmac_lib.c` and included by DWMAC100/1000 DMA files.

## Integration Points
`dwmac100_dma.c` and `dwmac1000_dma.c` use this header for descriptor base programming, interrupt masks, and shared helper callbacks. `dwmac_lib.c` implements the declared helpers and is called through `struct stmmac_dma_ops` by the stmmac core.

## Risks
The header represents older DMA CSR layouts; using it for DWMAC4 channels would target wrong offsets. Interrupt masks are direction-filtered by shared handlers, so bit definitions must match hardware summary behavior. AXI fields are shared with DWMAC1000 configuration and depend on platform-provided burst settings.

## Test/Build Signals
Build signals are successful compilation of `dwmac_lib.c`, `dwmac100_dma.c`, and `dwmac1000_dma.c`. Runtime signals include DMA reset, poll-demand writes, interrupt enable/disable, status clearing, RX/TX start/stop, AXI configuration, and register dumps on DWMAC100/1000 hardware.
