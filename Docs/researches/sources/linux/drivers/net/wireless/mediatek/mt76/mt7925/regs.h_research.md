# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/regs.h

## Purpose
This header defines MT7925-specific register addresses and bitfields on top of the shared MT792x register map. It supplies register constants for MDP receive filtering, WFDMA interrupts/rings, HIF remapping, WTBL updates, and reset state.

## Important APIs/Data Structures
Important definitions include `MT_MDP_*` filter registers, `MT_WFDMA0_HOST_INT_ENA`, RX/TX done interrupt masks, `MT_RX_DATA_RING_BASE`, HIF remap registers (`MT_HIF_REMAP_L1`, `MT_HIF_REMAP_L2`, `MT_HIF_REMAP_BASE_L1/L2`), and WTBL update fields (`MT_WTBL_UPDATE_WLAN_IDX`, `MT_WTBL_UPDATE_ADM_COUNT_CLEAR`).

## Control Flow
The header has no direct control flow. Its definitions are consumed by PCIe register translation, DMA setup, interrupt enable/ack paths, MAC initialization, and WTBL maintenance.

## Dependencies
It includes `../mt792x_regs.h`, so it extends the shared MT792x register namespace. It depends on Linux bitfield macros such as `BIT()` and `GENMASK()` through included kernel headers.

## Integration Points
`pci.c` uses the HIF remap constants and PCIe interrupt register. `pci_mac.c` and `mt792x_dma.c` use interrupt masks and WFDMA ring constants. MT7925 MAC/MCU code uses MDP and WTBL definitions to program hardware behavior.

## Risks
Register definitions are hardware ABI. A wrong address, mask, or conditional `MT_HIF_REMAP_BASE_L2` value can corrupt unrelated hardware blocks or break indirect register access. Interrupt mask changes can leave rings unserviced or over-enable interrupts.

## Test/Build Signals
Build validates constant availability. Runtime signals include correct register remapping, successful DMA ring allocation/start, expected interrupts for RX/TX/MCU completion, and stable WTBL updates.
