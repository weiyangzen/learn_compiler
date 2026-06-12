# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_regs.h

## Purpose
This header centralizes igc MMIO register offsets and the convenience macros used to read and write them. The listed registers cover general device control, queue descriptors, interrupt moderation, statistics, time synchronization, PTM, TSN/Qav/Qbv, wakeup, EEE, and latency tolerance reporting.

## Important APIs/Data Structures
- The only declared function is `u32 igc_rd32(struct igc_hw *hw, u32 reg)`, the read primitive behind the local `rd32()` macro.
- `wr32(reg, val)` maps to `writel()` against `hw->hw_addr + reg`, while `wrfl()` forces a posted-write flush by reading `IGC_STATUS`.
- `array_wr32()` and `array_rd32()` support indexed register arrays by adding `offset << 2`.
- Queue register macros include `IGC_TDBAL()`, `IGC_TDBAH()`, `IGC_TDLEN()`, `IGC_TDH()`, `IGC_TDT()`, `IGC_RXDCTL()`, `IGC_SRRCTL()`, and related queue offsets.
- PTP and PTM registers include `IGC_SYSTIML/H`, `IGC_TIMINCA`, `IGC_TIMADJ`, timestamp capture registers, `IGC_TSAUXC`, `IGC_TSSDP`, and the `IGC_PTM_*` block.
- TSN/FPE register names include `IGC_TQAVCTRL`, `IGC_TXQCTL()`, `IGC_GTXOFFSET`, `IGC_BASET_*`, `IGC_QBVCYCLET*`, `IGC_STQT()`, `IGC_ENDQT()`, `IGC_TQAVCC()`, `IGC_TQAVHC()`, and `IGC_TXARB`.

## Control Flow
This file does not implement runtime control flow; it defines symbolic access points that driver C files compose into hardware programming sequences. The flow pattern is read-modify-write through `rd32()` and `wr32()`, followed by `wrfl()` when the caller needs to guarantee that a posted MMIO write reached the device.

## Dependencies
The header assumes a local `struct igc_hw *hw` variable is in scope for the `rd32`, `wr32`, `wrfl`, and array access macros. It depends on Linux MMIO helpers such as `writel()` and on `igc_hw` carrying an `hw_addr` mapping. Register bit definitions used with these offsets live in adjacent igc headers, while this file supplies the numeric addresses.

## Integration Points
The listed igc source files use this header indirectly through `igc.h`. `igc_ptp.c` relies on the time sync and PTM offsets, `igc_tsn.c` relies on TSN/Qav/Qbv offsets, and ring configuration code uses queue descriptor and interrupt registers. Statistics and wakeup/EEE registers feed ethtool, power management, and link-management paths elsewhere in the driver.

## Risks
The access macros capture `hw` implicitly, so misuse in a scope without the expected variable name can fail compilation or access the wrong device context. Offsets are hardware contract values; a wrong constant can silently corrupt unrelated registers. Read-to-clear statistic registers and posted-write behavior require callers to know side effects. Some registers are indexed, so queue index versus register index mistakes can program the wrong queue.

## Test/Build Signals
Build errors around `hw` scope or undefined register names are the primary compile-time signals. Runtime validation comes from successful probe, queue bring-up, PTP/TSN operation, ethtool statistics, interrupt delivery, and absence of MMIO faults. Hardware-oriented tests should include reset, link up/down, timestamping, TSN scheduling, and suspend/resume because those paths exercise distinct register blocks.
