# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/regs.h

## Purpose
This header is the MT7603/MT7628 register and bitfield map. It gives the rest of the driver symbolic names for hardware blocks, register offsets, field masks, queue IDs, remap windows, WTBL access, MIB counters, beacon timers, DMA/PSE scheduling, PHY/AGC controls, LED registers, and eFuse/client physical addresses.

## Important APIs/Data Structures
The file is mostly macro data rather than C APIs. Register block helpers such as `MT_MCU()`, `MT_HIF()`, `MT_PSE()`, `MT_WF_PHY()`, `MT_WF_AGG()`, `MT_WF_DMA()`, `MT_WF_ARB()`, `MT_WF_TMAC()`, `MT_WF_RMAC()`, `MT_WF_SEC()`, `MT_WTBL_OFF()`, `MT_LPON()`, `MT_INT_WAKEUP()`, and `MT_MIB()` convert block-relative offsets into absolute MMIO offsets.

Interrupt definitions include RX/TX done bits, coherent DMA errors, MAC IRQ 3, and MCU command interrupts. DMA definitions cover global WPDMA configuration, ring bases, reset indexes, debug selection, page counts, scheduler registers, queue priorities, and flow-control thresholds. MAC/PHY definitions cover AGC/RXTD/PHYCTRL counters, aggregation retry and BA limits, WMM contention values, beacon/CAB start and flush bits, TMAC timing/RTS/IFS controls, RMAC filter bits, BSSID/MAC address slots, BA reset, and security control.

WTBL macros define update bits, RIUCR rate fields, and base addresses used by station table programming. LPON macros define TSF and TBTT/pre-TBTT programming. MIB macros expose CCA, PSCCA, ED, and aggregation counters. LED and client/eFuse physical addresses support remapped access outside the normal compact register window.

## Control Flow
There is no executable flow. Runtime code uses these macros to build register addresses and field values for initialization, interrupt handling, DMA setup, MAC timing, WTBL updates, beacon scheduling, statistics collection, LED control, and calibration/eFuse access.

## Dependencies
The macros rely on Linux bit helpers such as `BIT()` and `GENMASK()` being available through including translation units. They are consumed by mt7603 core files and assume mt76 register helpers such as `mt76_rr`, `mt76_wr`, `mt76_set`, `mt76_clear`, `mt76_rmw`, and field-prep/get helpers.

## Integration Points
`mt7603.h` includes this file and exports the register vocabulary to all mt7603 implementation files. PCI and SoC probe code use `MT_HW_CHIPID`, `MT_HW_REV`, and `MT_INT_MASK_CSR`. DMA code uses WPDMA, HIF, PSE, and queue macros. MAC code uses RMAC/TMAC/AGG/WTBL/LPON/MIB definitions. MCU or remap code uses MCU remap and physical LED/eFuse/client addresses.

## Risks
This file encodes hardware ABI. An incorrect address, bit position, or mask can silently corrupt unrelated registers. Some macros combine physical addresses and remap-window addresses, so callers must know whether an address requires remapping. Queue ID and WTBL constants must stay aligned with driver queue allocation and station index policy.

## Test/Build Signals
Compile-time signals include successful expansion in all mt7603 objects and no duplicate or malformed macro errors. Runtime signals include correct ASIC revision reads, interrupt delivery, stable DMA ring operation, sane MIB/debugfs counters, working beacon timers, successful WTBL programming, and valid LED/eFuse access on supported hardware.
