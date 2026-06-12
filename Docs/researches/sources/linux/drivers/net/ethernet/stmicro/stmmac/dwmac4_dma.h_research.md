# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.h

## Purpose
This header defines the DWMAC4 DMA register map, per-channel address helpers, interrupt/status masks, system bus/AXI fields, TBS control bits, and prototypes for shared DWMAC4 DMA library helpers.

## Important APIs/Data Structures
Important definitions include `DMA_BUS_MODE`, `DMA_SYS_BUS_MODE`, `DMA_AXI_BUS_MODE`, `DMA_TBS_CTRL`, channel base helpers using optional `struct dwmac4_addrs`, channel TX/RX control registers, descriptor base/end/ring-length registers, interrupt enable bits, status bits and masks, RX watchdog, current descriptor/buffer registers, and prototypes for reset, IRQ enable/disable, start/stop, interrupt, ring length, and tail pointer helpers.

## Control Flow
The only executable logic is `dma_chanx_base_addr()`, which applies optional channel base overrides from platform data before adding the channel offset. The macros built on it drive all DWMAC4 per-channel MMIO access in DMA and lib code.

## Dependencies
It depends on Linux bit macros and stmmac platform data definitions for `struct dwmac4_addrs` and `struct stmmac_priv`. It is consumed by `dwmac4_dma.c` and `dwmac4_lib.c`.

## Integration Points
Operation tables in `dwmac4_dma.c` reference helper prototypes from this header. `dwmac4_lib.c` implements the declared functions and uses the register helpers for platforms with default or shifted DMA channel layouts. Stmmac core calls those helpers through `struct stmmac_dma_ops`.

## Risks
Interrupt masks differ between DWMAC4 and DWMAC4.10; using the wrong default mask can hide normal/abnormal interrupts. Optional address remapping must remain consistent across DMA and MTL helpers. TBS and EAME bits affect advanced scheduling and 64-bit DMA address handling.

## Test/Build Signals
Build signal is successful compilation of DWMAC4 DMA users. Runtime signals include correct per-channel register access, RX/TX interrupt masking/unmasking, ring length and tail pointer updates, 64-bit descriptor address handling, DMA status clearing, and TBS fault-timeout control writes.
