# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_ptp.c

## Purpose

This file implements PTP hardware clock support, timestamp configuration, PTP packet traps, TX timestamp queueing/completion, RX/TX hardware timestamp policy, and periodic output pins for Ocelot.

## Important APIs/Data Structures

- PHC callbacks include `ocelot_ptp_gettime64()`, `settime64()`, `adjtime()`, `adjfine()`, `verify()`, and `enable()`.
- Timestamp configuration APIs are `ocelot_hwstamp_get()`, `ocelot_hwstamp_set()`, and `ocelot_get_ts_info()`.
- TX timestamp APIs are `ocelot_port_txtstamp_request()` and `ocelot_get_txtstamp()`.
- Trap helpers create VCAP IS2 filters for L2 PTP, IPv4 UDP event/general PTP, and IPv6 UDP event/general PTP.
- Per-port TX timestamp SKB queues use `OCELOT_SKB_CB()` fields for timestamp ID, PTP class, command, clone, and enqueue time.

## Control Flow

PHC get/set/adjust operations serialize register access with `ptp_clock_lock`. Small time adjustments use the hardware delta action; larger adjustments fall back to read-modify-set. Frequency adjustment computes a period adjustment and disables adjustment when the requested correction is zero or outside hardware range.

Per-out enable resolves a PTP pin, validates start/phase and duty-cycle parameters, and programs waveform registers for PPS or generic periodic output. Hardware timestamp set maps Linux TX types to IFH rewrite commands and RX filters to L2/L4 trap installation. Trap setup updates `ocelot_port->trap_proto` only after VCAP add/delete succeeds.

TX timestamp request validates PTP packets, handles one-step Sync origin timestamping when possible, otherwise clones the SKB, assigns an available timestamp ID, and queues it. Completion reads `SYS_PTP_STATUS`, matches timestamp ID and sequence ID against queued SKBs, reads the hardware timestamp, completes the SKB timestamp, and advances the hardware FIFO.

## Dependencies

The file depends on Linux PTP clock APIs, PTP packet classification, Ocelot PTP/SYS/VCAP register definitions, VCAP trap helpers, SKB timestamp APIs, `ptp_clock_lock`, `ts_id_lock`, and per-port timestamp stats maintained by `ocelot_stats.c`.

## Integration Points

`ocelot_net.c` exposes timestamp get/set and calls TX timestamp request during transmit. FDMA RX uses Ocelot extracted frame metadata and PTP RX helpers outside this file. VCAP traps make selected PTP event/general messages reach the CPU for timestamping.

## Risks

Timestamp ID management depends on stale queue cleanup and sequence-ID matching to avoid completing the wrong SKB. One-step support only applies to Sync packets without two-step flag, otherwise it falls back to two-step. The source contains a duplicated `struct timespec64 ts_on;` declaration inside duty-cycle handling, which would be a compile risk in a normal build. Per-out start-time support is limited and intentionally rejects nonzero absolute starts except PPS phase nanoseconds.

## Test/Build Signals

Build signals include PTP, VCAP, SYS, and timestamping symbols. Runtime signals include successful PHC registration, `phc2sys`/`testptp` get/set/adj behavior, hwtstamp ioctl acceptance for supported filters, trapped PTP packets reaching the CPU, TX timestamps completing before timeout, and timestamp stats showing packets/lost/errors.
