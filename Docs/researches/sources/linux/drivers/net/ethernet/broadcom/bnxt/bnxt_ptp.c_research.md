# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.c

## Purpose

`bnxt_ptp.c` implements Precision Time Protocol and hardware timestamp support for the `bnxt` driver. It registers a Linux PHC, maps device reference clock registers, maintains a cyclecounter/timecounter, configures firmware timestamp filters, handles TX/RX timestamp conversion, supports PPS/TSIO pins, services queued TX timestamp requests, and exposes optional cross-timestamp support.

## Important APIs/Data Structures

- `bnxt_ptp_parse()` classifies PTP packets and extracts sequence id and header offset.
- `bnxt_ptp_settime()`, `bnxt_ptp_gettimex()`, `bnxt_ptp_adjtime()`, and `bnxt_ptp_adjfine()` implement `ptp_clock_info` time operations.
- `bnxt_refclk_read()` and `bnxt_refclk_read_low()` read mapped reference clock registers with firmware-reset serialization.
- `bnxt_hwrm_port_ts_query()` queries firmware for TX timestamps or current time.
- `bnxt_ptp_cfg_tstamp_filters()`, `bnxt_hwtstamp_set()`, and `bnxt_hwtstamp_get()` implement socket timestamp filter configuration.
- `bnxt_ptp_cfg_pin()`, `bnxt_ptp_cfg_event()`, `bnxt_ptp_perout_cfg()`, `bnxt_ptp_enable()`, `bnxt_ptp_pps_init()`, and `bnxt_ptp_reapply_pps()` implement PPS and external timestamp pin behavior.
- `bnxt_ptp_ts_aux_work()` is the PHC auxiliary worker for TX timestamp polling and periodic overflow maintenance.
- `bnxt_ptp_get_txts_prod()`, `bnxt_get_tx_ts_p5()`, `bnxt_get_rx_ts_p5()`, and `bnxt_tx_ts_cmp()` integrate with the datapath.
- `bnxt_ptp_init()`, `bnxt_ptp_init_rtc()`, `bnxt_ptp_rtc_timecounter_init()`, and `bnxt_ptp_clear()` manage lifecycle.
- `bnxt_ptp_caps` is the template `ptp_clock_info`.

## Control Flow

Initialization maps PTP reference-clock registers, frees/recreates PHC state when PPS capabilities change, initializes locks and timecounter state, configures RTC or non-RTC mode, registers for driver events, optionally initializes PPS pins, optionally enables x86/PTM cross-timestamping, registers the PHC, clears stats, starts the auxiliary worker on P5+ chips, and sets the TX timestamp timeout.

For hwtstamp setup, `bnxt_hwtstamp_set()` validates requested TX/RX modes, maps Linux filters to firmware PTP message masks and RX capture flags, calls `bnxt_hwrm_ptp_cfg()`, and rolls back local state on failure. TX timestamping reserves a slot, records sequence/header metadata, stores the skb after completion, and uses the aux worker to query firmware until a timestamp arrives or timeout is reached. RX timestamping extends a 32-bit packet timestamp to 48 bits using cached high bits and converts it through the timecounter. PPS events arrive as firmware async data, are converted to nanoseconds, and are delivered to the PTP core as PPS or external timestamp events.

## Dependencies

The file depends on Linux PTP, net timestamp, ptp packet parsing, clocksource/timecounter, PCI, netdevice, skbuff, and optional x86 ART/PTM APIs. Local dependencies include `bnxt.h`, `bnxt_hwrm.h`, and `bnxt_ptp.h`. Firmware interactions use HWRM PTP, MAC config, port timestamp query, and pin config commands.

## Integration Points

The netdevice hwtstamp ioctl path calls `bnxt_hwtstamp_set/get()`. The TX path uses `bnxt_ptp_parse()` and TX timestamp queue helpers, while completion paths call `bnxt_get_tx_ts_p5()` or `bnxt_tx_ts_cmp()`. RX paths use `bnxt_get_rx_ts_p5()`. Ettool timestamp info and stats read `bp->ptp_cfg`. Firmware reset/reopen paths call init/clear and `bnxt_ptp_reapply_pps()`.

## Risks

Time correctness depends on locking and overflow maintenance. The 23-bit shifted cyclecounter path can overflow without periodic reads, and 32-bit packet timestamps need a fresh `old_time` high cache. TX timestamp queue depth is four, so bursts can return `-ENOSPC` and increment error stats. HWRM timestamp query timeout handling must avoid freeing skbs too early. PPS pin usage and firmware event type decoding must stay aligned with HSI definitions. Register mapping differs between P5 and P7 chips and fails if register base assumptions are wrong.

## Test/Build Signals

Build signals include PTP-enabled kernel builds and optional `CONFIG_X86` cross-timestamp code. Runtime signals include PHC registration, `phc2sys`/`ptp4l` operation, successful `SIOCSHWTSTAMP`, TX/RX hardware timestamps, no leaked timestamp skbs on close/reset, PPS external/perout configuration, crosstimestamp availability on PTM+ART systems, and sane ethtool timestamp counters.
