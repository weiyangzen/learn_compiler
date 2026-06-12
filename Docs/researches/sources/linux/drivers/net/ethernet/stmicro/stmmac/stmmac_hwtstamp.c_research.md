# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_hwtstamp.c

## Purpose
This file implements hardware timestamp and PTP timer callbacks for STMMAC. It configures timestamp control bits, sub-second increments, system time initialization and adjustment, addend updates, system/PTP time reads, timestamp interrupt handling, and latency correction for supported cores.

## Important APIs/Data Structures
- `stmmac_ptp` exports the generic GMAC4/XGMAC hardware timestamp callback table.
- `dwmac1000_ptp` exports the older GMAC timestamp callback table with legacy read/interrupt functions.
- `config_hw_tstamping()`, `config_sub_second_increment()`, `init_systime()`, `config_addend()`, `adjust_systime()`, `get_systime()`, and `get_ptptime()` implement the core timer API.
- `timestamp_interrupt()` raises PTP external timestamp events for auxiliary snapshots.

## Control Flow
- Hardware timestamp config masks only timestamp-related control bits, then applies requested bits.
- Sub-second increment is computed from PTP clock rate, fine/coarse mode, and decimal versus binary rollover mode, then written to `PTP_SSIR`.
- System time/addend updates write staging registers, set command bits, and poll until hardware clears them.
- Time reads sample seconds before and after nanoseconds to avoid rollover races.
- Timestamp interrupts wake waiters for internal snapshot mode, otherwise clear timestamp status and emit PTP external timestamp events when enabled.
- Latency correction reads ingress/egress latency registers and writes correction registers with format-specific scaling.

## Dependencies
- Includes `common.h`, `stmmac_ptp.h`, `dwmac4.h`, and `stmmac.h`.
- Uses PTP clock event APIs, polling helpers, read locks, wait queues, and hardware timestamp constants.
- Older `dwmac1000_*` helper functions are referenced from the PTP header/other implementation.

## Integration Points
- `hwif.c` copies these tables into selected hardware callback slots.
- PTP registration and timestamp ioctl paths call these callbacks through `hwif.h`.
- Descriptor code provides per-packet timestamps while this file manages the PHC/system timer and auxiliary events.
- `dwxgmac2_core.c` provides MAC TX timestamp retrieval for XGMAC where descriptor TX timestamp status is not supported.

## Risks
- PTP update bits require polling; timeout handling prevents hanging on stuck hardware.
- Binary versus decimal rollover mode changes nanosecond scaling and latency correction math.
- Interrupt handling reads status registers that may clear events; ordering with PTP locks and wait queues matters.
- `ptp_clock` may be absent, so timestamp info and event paths must guard usage.

## Test/Build Signals
- Build should resolve both exported timestamp operation tables.
- Runtime validation includes `ethtool -T`, hardware timestamp socket tests, PHC adjustment, PPS/external timestamp events, and latency correction on supported SoCs.
