# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac100_dma.c

## Purpose
This file implements DMA operations for DWMAC100. It programs the older CSR-style DMA bus mode, descriptor list base addresses, TX threshold mode, DMA register dumps, and missed-frame diagnostics while reusing shared DWMAC DMA helpers for reset, start/stop, IRQ masking, and interrupt handling.

## Important APIs/Data Structures
`dwmac100_dma_ops` is the `struct stmmac_dma_ops` table. Important helpers are `dwmac100_dma_init()`, `dwmac100_dma_init_rx()`, `dwmac100_dma_init_tx()`, `dwmac100_dma_operation_mode_tx()`, `dwmac100_dump_dma_regs()`, and `dwmac100_dma_diagnostic_fr()`. Inputs include `struct stmmac_dma_cfg`, descriptor DMA addresses, and `struct stmmac_extra_stats`.

## Control Flow
Initialization writes PBL into `DMA_BUS_MODE` and masks default interrupts. RX/TX channel init writes descriptor base addresses to receive and transmit list registers. TX operation mode selects one of the available transmit threshold values; RX store-and-forward is not implemented here. Diagnostic polling reads the missed-frame counter and increments overflow and missed-frame software counters with saturation handling.

## Dependencies
The file depends on `dwmac100.h` for DWMAC100-specific DMA fields and `dwmac_dma.h` for shared register offsets and helper prototypes. Common runtime helpers are implemented in `dwmac_lib.c`.

## Integration Points
The stmmac DMA engine calls this table when the hardware is DWMAC100. Shared helpers provide DMA reset, RX/TX poll demand, IRQ enable/disable, start/stop, and interrupt processing. EtHTool stats or periodic diagnostics consume missed-frame accounting through `dma_diagnostic_fr`.

## Risks
Only TX operation mode is customized; using unsupported RX threshold behavior would require new hardware validation. PBL programming relies on platform `dma_cfg->pbl` being valid for the old CSR field width. Missed-frame counter overflow handling uses fixed increments, so changing masks affects long-running statistics.

## Test/Build Signals
Build signals are successful `dwmac100_dma_ops` compilation and linkage against shared DWMAC DMA helpers. Runtime signals include successful DMA reset, descriptor base programming, TX threshold changes, RX/TX interrupt delivery, missed-frame counter updates under RX pressure, and stable traffic on DWMAC100 systems.
