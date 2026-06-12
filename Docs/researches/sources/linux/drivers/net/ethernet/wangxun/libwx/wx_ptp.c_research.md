# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_ptp.c

## Purpose

This file implements Precision Time Protocol hardware clock support for Wangxun libwx devices. It registers a PHC, maintains cyclecounter/timecounter conversion, supports clock adjustment and setting, configures hardware timestamp filters, services TX/RX hardware timestamps, detects timestamp hangs, handles periodic overflow work, supports selected 1PPS/perout output modes, and exposes hwtstamp get/set helpers.

## important APIs/data structures

- PHC callbacks include `wx_ptp_adjfine`, `wx_ptp_adjtime`, `wx_ptp_gettimex64`, `wx_ptp_settime64`, `wx_ptp_do_aux_work`, and optional `wx_ptp_feature_enable`.
- Exported lifecycle APIs: `wx_ptp_init`, `wx_ptp_reset`, `wx_ptp_reset_cyclecounter`, `wx_ptp_suspend`, and `wx_ptp_stop`.
- Exported timestamp APIs: `wx_ptp_rx_hwtstamp`, `wx_hwtstamp_get`, `wx_hwtstamp_set`, and `wx_ptp_check_pps_event`.
- `wx->hw_cc`, `wx->hw_tc`, and `wx->hw_tc_lock` hold the cyclecounter/timecounter state.
- `wx->ptp_caps`, `wx->ptp_clock`, `wx->tstamp_config`, `wx->ptp_tx_skb`, `WX_STATE_PTP_TX_IN_PROGRESS`, and PTP statistic counters are key runtime state.
- MAC-specific increment constants and shifts select the SYSTIME tick programming for `wx_mac_sp`, `wx_mac_aml`, `wx_mac_aml40`, and `wx_mac_em`.

## control flow

- Initialization starts with `wx_ptp_init`, initializes the seqlock, creates or reuses the PHC, resets PTP hardware and counters, schedules auxiliary work, and marks PTP running.
- `wx_ptp_create_clock` fills `ptp_clock_info` based on MAC type, including max adjustment and whether perout/PPS is supported, then calls `ptp_clock_register`.
- Clock reads sample hardware high/low time registers with system timestamp bracketing, then convert cycles to nanoseconds through a seqlock-protected timecounter.
- Frequency and time adjustments update the hardware increment register or software timecounter and then reprogram PPS output if active.
- Timestamp mode changes validate TX type and RX filter, configure L2 ethertype filters when needed, program TX/RX timestamp control registers, update flags only after hardware writes, and clear stale TX/RX timestamp state.
- TX timestamp work polls for a valid TX timestamp, converts it, returns it through `skb_tstamp_tx`, frees the saved skb, and clears the in-progress bit; watchdog logic clears stuck TX state after timeout.
- RX timestamping reads latched RX timestamp registers for packets with timestamp status, while auxiliary work can clear a stuck RX timestamp latch.
- PPS/perout setup calculates the next one-second boundary, optionally asks firmware through `wx_set_pps`, programs target registers and SDP functions, and re-arms events in `wx_ptp_check_pps_event`.

## Dependencies

- Linux PTP, clocksource/timecounter, skb timestamp, netdevice, PCI, jiffies, and seqlock APIs.
- Internal hardware/register definitions from `wx_type.h`, exported declarations in `wx_ptp.h`, and firmware PPS helper `wx_set_pps` from `wx_hw.h`.
- Data-path integration from `wx_lib.c` supplies TX timestamp requests/completions and calls RX timestamp conversion.

## integration points

- Netdev hwtstamp operations call `wx_hwtstamp_get` and `wx_hwtstamp_set`.
- Ettool timestamp info and stats in `wx_ethtool.c` report PHC index and counters maintained here.
- TX path in `wx_lib.c` marks timestamped skbs, stores `wx->ptp_tx_skb`, and schedules the PTP worker on completion.
- RX path in `wx_lib.c` calls `wx_ptp_rx_hwtstamp` when descriptors indicate a timestamp.
- Interrupt handlers can call `wx_ptp_check_pps_event` to reprogram periodic output after target-time events.

## Risks

- The cyclecounter/timecounter state must be updated under `hw_tc_lock`; unsynchronized changes can produce non-monotonic or incorrect timestamps.
- Only one TX timestamp can be outstanding; concurrent timestamp requests are skipped and counted.
- RX timestamp registers can latch if a timestamped packet is dropped; the auxiliary hang check is needed to recover future timestamping.
- Timestamp filter programming accepts only supported PTP modes and normalizes several PTPv2 requests to `HWTSTAMP_FILTER_PTP_V2_EVENT`.
- PPS support varies by MAC type, and firmware `wx_set_pps` failures would affect external clock output even if PHC registration succeeds.

## test/build signals

- Build signal: exported symbols must match `wx_ptp.h`, and PTP support must compile against current kernel `ptp_clock_info` and hwtstamp APIs.
- Runtime signal: PHC registration logs, valid `ethtool -T` PHC index, `phc2sys`/`testptp` reads, and hwtstamp ioctl success validate initialization.
- Runtime signal: TX/RX timestamp packet tests should increment success counters without growing timeout/skipped/cleared counters unexpectedly.
- Runtime signal: changing link speed or resetting the device should call `wx_ptp_reset_cyclecounter`/`wx_ptp_reset` and preserve usable PHC behavior.
- Failure signal: TX timestamp timeouts, RX latch clear warnings, invalid hwtstamp filter errors, or PPS setup errors identify PTP regressions.
