# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/regs.h

## Purpose
This header defines MT7921-specific register addresses and bit masks that supplement shared `mt792x_regs.h`, especially for MDP, WFDMA interrupt masks, RX ring base, HIF L1 remap, WFSYS reset, and WTBL update controls.

## Important APIs/data structures
The file is all macros. Important groups include `MT_MDP_*` registers and RX routing masks, `MT_WFDMA0_HOST_INT_ENA` and host TX/RX done bits, aggregate interrupt masks such as `MT_INT_RX_DONE_ALL`, `MT_INT_TX_DONE_MCU`, and `MT_INT_TX_DONE_ALL`, `MT_RX_DATA_RING_BASE`, `MT_HIF_REMAP_L1` field masks, `MT_WFSYS_SW_RST_B`, and WTBL update fields including `MT_WTBL_UPDATE_WLAN_IDX` and `MT_WTBL_UPDATE_ADM_COUNT_CLEAR`.

## Control flow
There is no executable flow. The macros are consumed by register accessors and DMA/interrupt setup code. Address flow for high physical registers is completed by `mt7921_reg_map_l1()` in `mt7921.h`.

## Dependencies
It includes `../mt792x_regs.h` for shared base macros such as WFDMA and WTBL top definitions. It depends on Linux bit helpers (`BIT`, `GENMASK`) and is included by `mt7921.h`.

## Integration points
`init.c` uses MDP registers in `mt7921_mac_init()`. `pci.c` uses interrupt masks, RX ring base, and remap fields. `mac.c` uses WTBL update registers. Bus reset and low-level register access paths use `MT_WFSYS_SW_RST_B` and remap definitions through shared helpers.

## Risks
Wrong interrupt masks can cause lost completions or interrupt storms. WTBL update masks affect station accounting and cleanup. L1 remap field mistakes can redirect register access to the wrong physical window. Since these macros are shared by all buses through common code, hardware-generation differences must be handled outside or added carefully.

## Test/build signals
Compile coverage is broad through all MT7921 variants. Runtime signals include working RX/TX interrupts, successful DMA data ring operation, correct WTBL accounting clear, and successful high-register access during probe.
