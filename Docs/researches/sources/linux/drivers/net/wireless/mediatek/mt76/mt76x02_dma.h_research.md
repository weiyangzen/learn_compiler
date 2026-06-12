# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_dma.h

## Purpose
Shared DMA/FCE descriptor definitions for mt76x02 TX, RX, and MCU command framing. It also declares MMIO DMA lifecycle functions and a polling helper.

## Important APIs/Data Structures
Defines `MT_TXD_INFO_*`, `MT_RX_FCE_INFO_*`, `MT_MCU_MSG_*`, `MT_RX_HEADROOM`, `MT76X02_RX_RING_SIZE`, and `enum dma_msg_port`. Inline `mt76x02_wait_for_wpdma` polls WPDMA busy bits; exported prototypes include `mt76x02_dma_init` and `mt76x02_dma_disable`.

## Control Flow
No standalone flow; consumers encode TX descriptors, decode MCU responses, and poll WPDMA idle using the constants. MMIO initialization uses the declared functions to allocate rings and enable interrupts.

## Dependencies
Depends on shared register definitions, mt76 DMA core (`dma.h`), bitfield macros, and common mt76x02 device definitions.

## Integration Points
Used by `mt76x02_mmio.c`, `mt76x02_txrx.c`, `mt76x02_usb_core.c`, and USB MCU framing. It is the contract between skb preparation and hardware/firmware DMA ports.

## Risks
Bitfield mistakes corrupt transfer length, queue selection, port routing, or MCU sequence matching. `MT_RX_HEADROOM` must remain large enough for `struct mt76x02_rxwi` as enforced by the MMIO build check.

## Test/Build Signals
Build failures catch missing constants or headroom mismatch. Runtime signals include successful TX/RX queue operation, MCU command responses, and absence of WPDMA timeout errors.
