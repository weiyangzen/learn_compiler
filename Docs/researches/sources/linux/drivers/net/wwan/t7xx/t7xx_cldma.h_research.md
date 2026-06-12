# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_cldma.h

## Purpose
Defines the T7xx CLDMA hardware register map, queue constants, interrupt masks, reset bits, address modes, direction enum, hardware context structure, and low-level helper prototypes.

## Important APIs/Data Structures
Important constants include TX/RX queue counts, `CLDMA_ALL_Q`, TX/RX and empty interrupt masks, AO/PD base physical addresses, UL/DL start/status/config registers, L2/L3 interrupt registers, busy mask registers, and infrastructure reset bits. `enum mtk_txrx` distinguishes TX/RX paths. `enum t7xx_hw_mode` defines supported address widths. `struct t7xx_cldma_hw` stores hardware mode, AP AO/PDN MMIO bases, and PCI interrupt ID.

## Control Flow
The header is declarative. It enables higher layers to map CLDMA register offsets and call helper functions for queue lifecycle and interrupt management.

## Dependencies
Depends on Linux bit macros and integer types. It is consumed by both low-level register implementation and HIF CLDMA orchestration.

## Integration Points
Integrated by `t7xx_cldma.c` and `t7xx_hif_cldma.c`. Its register definitions connect T7xx PCI address translation to modem control-channel DMA queues.

## Risks
Register constants are hardware ABI. Any incorrect offset or mask impacts all CLDMA control-plane traffic. `CLDMA_ALL_Q` assumes eight queues and must remain aligned with `CLDMA_TXQ_NUM`/`CLDMA_RXQ_NUM`.

## Test/Build Signals
Compilation validates function prototypes and constants used by HIF code. Hardware validation should compare register programming sequences against the T7xx programming guide and verify interrupt bits for queue done, empty queue, and error conditions.
