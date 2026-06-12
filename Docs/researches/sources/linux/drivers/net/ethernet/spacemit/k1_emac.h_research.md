# Research: sources/linux/drivers/net/ethernet/spacemit/k1_emac.h

## Purpose
This header defines the SpacemiT K1 EMAC hardware register map, bit fields, DMA descriptor layout, and hardware statistics layout consumed by `k1_emac.c`.

## Important APIs/Data Structures
The header provides APMU control/delay-line bits, DMA register offsets and interrupt bits, MAC register offsets and control bits, MDIO fields, RX/TX descriptor bit definitions, register dump counts, and delay-line step constants. `struct emac_desc` is the four-word hardware descriptor used for both RX and TX. `union emac_hw_tx_stats` and `union emac_hw_rx_stats` define ordered 64-bit software accumulators that map by index to hardware counters.

## Control Flow
There is no executable control flow. The definitions drive register programming in initialization, interrupt handling, descriptor preparation, link adjustment, ethtool register dumps, and statistics reads.

## Dependencies
The file includes `<linux/stddef.h>` and expects common kernel bit macros such as `BIT`, `GENMASK`, and field helpers to be available through includers. It is private to the SpacemiT driver.

## Integration Points
`k1_emac.c` uses every major group: APMU bits for syscon mode selection, DMA and MAC offsets for MMIO, descriptor bits for TX/RX ring ownership, and stats unions for rtnl/ethtool reporting. The stats union order is an implicit ABI with the hardware counter index sequence.

## Risks
Several names and definitions are fragile hardware contracts. `MREGBIT_PREAMBLE_LENGTH` is duplicated, and `MREGBIT_ACOOUNT_VLAN` appears misspelled but may be unused. Descriptor address fields are 32-bit in `struct emac_desc`, so DMA addressing assumptions must match the hardware and DMA mask. Any reorder of stats fields changes counter indexing in `emac_stats_update`.

## Test/Build Signals
Compile coverage through `k1_emac.c` validates macro availability and field-mask use. Runtime signals include correct descriptor ownership transitions, MDIO transactions using address/data masks, ethtool register dump length matching `EMAC_DMA_REG_CNT + EMAC_MAC_REG_CNT`, and stats counters matching hardware documentation.
