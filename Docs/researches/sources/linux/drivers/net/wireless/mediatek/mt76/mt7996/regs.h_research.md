# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/regs.h

## Purpose
This header defines MT7996/MT7992/MT7990 register address helpers, register descriptor structures, and bit masks used by the mt7996 driver. It is the hardware address contract for RRO, PLE/PSE, TMAC, RMAC, DMA, MIB, WTBL, MCU, remap, LED, PCIe, and PHY/RF debug blocks.

## Important APIs/Data Structures
The key data structures are `struct __map`, `struct __base`, and `struct mt7996_reg_desc`, which describe physical-to-remapped address windows and per-generation base/offset tables. `enum base_rev` and `enum offs_rev` index those tables. Macros such as `MT_WF_TMAC(_band, ofs)`, `MT_WFDMA0(ofs)`, `MT_INT_RX_DONE_ALL`, and `MT_HIF_REMAP_*` construct addresses and masks.

## Control Flow
There is no executable control flow. Runtime code includes this header, selects the appropriate `dev->reg` descriptor, then expands macros to compute register addresses and field masks before MMIO reads/writes.

## Dependencies
The header depends on kernel bit helpers such as `BIT`, `GENMASK`, and `FIELD_*` consumers, plus mt7996 device state fields like `dev->reg`, `dev->q_int_mask`, and chip predicates used by callers.

## Integration Points
It integrates with mt7996 initialization, DMA setup, interrupt handling, SER/recovery, WED/RRO setup, statistics, LED control, register remapping, and firmware exception collection.

## Risks
Incorrect offsets or masks can silently target the wrong hardware block, which may break DMA, interrupts, recovery, or RF configuration. Generation-specific aliases are risky because MT7996, MT7992, and MT7990 share names but not always bit positions or remap masks.

## Test/Build Signals
Build coverage comes from mt7996 objects that include this header. Runtime signals are successful probe, interrupt delivery, DMA traffic, RRO operation, LED behavior, and absence of firmware/SER register access faults.
