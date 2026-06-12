# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-reg.h

## Purpose
This header defines the XLGMAC hardware register map, bit positions, bit lengths, descriptor bit fields, fixed register values, and helper macros used for MAC, MMC, MTL, DMA, RSS, VLAN, and descriptor programming.

## Important APIs/Data Structures
There are no C functions or structs. The important API is the set of macros such as `MAC_TCR`, `DMA_CH_TCR`, `MTL_Q_TQOMR`, `MMC_*`, bit position/length pairs like `MAC_RCR_RE_POS/LEN`, descriptor fields like `TX_NORMAL_DESC3_OWN_POS`, and register address helpers `XLGMAC_MTL_REG()` and `XLGMAC_DMA_REG()`.

## Control Flow
The header has no executable flow. It enables hardware control flow in `dwc-xlgmac-hw.c` by making register addressing and bitfield updates explicit and reusable.

## Dependencies
It relies on pointer arithmetic over `pdata->mac_regs` and `channel->dma_regs`, and on bitfield manipulation macros from `dwc-xlgmac.h` used by callers.

## Integration Points
All XLGMAC implementation files include this header for register constants or descriptor metadata. `Kconfig` selects CRC/bitreverse support because the hardware code combines these register definitions with hash calculations.

## Risks
Every value is hardware ABI. Incorrect offsets or bit positions can silently misconfigure DMA, queues, filters, descriptor ownership, or interrupts. Some macros encode a specific maximum queue mapping layout up to twelve RX queues and must match hardware feature limits.

## Test/Build Signals
Build catches missing macro references only. Runtime validation requires successful hardware reset, descriptor DMA, interrupt enable/disable, queue mapping, VLAN/RSS filtering, MMC stat reads, and traffic across all enabled queues.
