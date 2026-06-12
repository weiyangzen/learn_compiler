# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.c

## Purpose

This file implements Linux PTP hardware clock operations for STMMAC. It adjusts frequency and time, reads/sets MAC system time, handles periodic output and external timestamp requests, optionally exposes cross timestamping, and registers/unregisters the PTP clock.

## Important APIs/data structures

The exported clock operation templates are `stmmac_ptp_clock_ops` and `dwmac1000_ptp_clock_ops`. Runtime registration uses `stmmac_ptp_register()` and `stmmac_ptp_unregister()`.

Important state lives in `struct stmmac_priv`: `ptp_clock_ops`, `ptp_lock`, `aux_ts_lock`, `ptp_clock`, `ptpaddr`, `default_addend`, `sub_second_inc`, `systime_flags`, `pps[]`, `dma_cap`, `plat`, `est`, and `est_lock`.

## Control flow

`stmmac_adjust_freq()` computes an adjusted addend with `adjust_by_scaled_ppm()` and writes it under `ptp_lock`. `stmmac_adjust_time()` converts a delta to seconds/nanoseconds, disables EST if needed, adjusts system time, then recalculates and re-enables EST based on the original base time and cycle time.

`stmmac_get_time()` and `stmmac_set_time()` wrap hardware reads/writes with the PTP lock. `stmmac_enable()` handles `PTP_CLK_REQ_PEROUT` by sanitizing start time, applying a safe offset, and calling `stmmac_flex_pps_config()`. For `PTP_CLK_REQ_EXTTS`, it serializes auxiliary snapshot configuration, enforces one active snapshot channel, updates flags, writes `PTP_ACR`, and polls FIFO clear completion.

Registration adapts operation counts from DMA capabilities, applies platform max adjustment and cross timestamp callback, initializes locks, and calls `ptp_clock_register()`.

## Dependencies

The file depends on STMMAC hardware helpers for addend/system-time/PPS/EST configuration, Linux PTP clock APIs, timekeeping cross timestamp APIs, locking, and register polling. It includes `stmmac.h` and `stmmac_ptp.h`.

## Integration points

The STMMAC core copies one of the clock-op templates into private state and calls register/unregister around device lifetime. Traffic-control EST uses the same hardware clock and is temporarily disabled during time adjustment to keep scheduled traffic coherent.

## Risks

PTP time changes can disrupt EST if recalculation or reconfiguration fails. `stmmac_enable()` rejects unsupported perout flags and allows only one external snapshot channel at a time. Time arithmetic protects against very-near past perout starts and `TIME64_MAX`, but invalid platform PTP rates or callbacks can still break registration quality.

## Test/build signals

Build requires PTP clock support and STMMAC helper declarations. Runtime signals include a `registered PTP clock` log, working `gettime64/settime64/adjtime/adjfine`, successful PPS configuration, auxiliary timestamp enable/disable, and correct unregister cleanup.
