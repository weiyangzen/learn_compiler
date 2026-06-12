# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.h

## Purpose

This header defines STMMAC PTP register offsets, timestamp-control bits, auxiliary snapshot bits, and exported PTP operation declarations. It is the register contract used by STMMAC PTP implementation and MAC-specific timestamp helpers.

## Important APIs/data structures

Register base offsets include `PTP_XGMAC_OFFSET`, `PTP_GMAC4_OFFSET`, and `PTP_GMAC3_X_OFFSET`. Register offsets cover timestamp control, sub-second increment, system time seconds/nanoseconds, update registers, addend, auxiliary control, auxiliary timestamp registers, timestamp correction, and MAC latency registers.

`enum aux_snapshot` maps auxiliary snapshot interrupt/status bit values. The header declares `dwmac1000_ptp_enable()`, `dwmac1000_get_ptptime()`, `dwmac1000_timestamp_interrupt()`, `stmmac_ptp_clock_ops`, and `dwmac1000_ptp_clock_ops`.

## Control flow

The header does not implement executable flow. It supplies symbolic constants used by PTP control paths to enable timestamping, select protocol filters, initialize or update system time, configure addends, control auxiliary snapshots, and select rollover mode.

## Dependencies

It assumes Linux bit macros and PTP core structures are available to including files. It forward-declares `struct ptp_clock_info`, `struct ptp_clock_request`, and `struct stmmac_priv`.

## Integration points

`stmmac_ptp.c` uses these definitions directly for generic PTP operations. GMAC1000-specific code can implement the declared `dwmac1000_*` functions and provide the legacy clock operation template. Hardware-interface selection can expose either generic or GMAC1000 PTP ops.

## Risks

The constants encode hardware register layouts; any MAC revision with different offsets or bit semantics needs separate handling before reusing them. Auxiliary snapshot bit construction with `PTP_ACR_ATSEN(index)` assumes valid small indexes matching hardware snapshot channels.

## Test/build signals

Compile coverage verifies that generic and GMAC1000 PTP code agree on declarations. Runtime signals are indirect: correct timestamp control, auxiliary timestamp interrupts, rollover behavior, and PTP clock operations in the implementation.
