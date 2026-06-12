# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.c

## Purpose
This file implements Precision Time Protocol support for Spectrum ASIC generations. It registers PHC clocks, adjusts and reads hardware time, enables PTP traps and timestamping, matches Spectrum-1 packets with separately delivered timestamps, handles Spectrum-2 CQE timestamps, configures per-port hardware timestamp requests, and exposes PTP-related ethtool stats.

## Important APIs/Data Structures
- Clock APIs: `mlxsw_sp1_ptp_clock_init/fini()` and `mlxsw_sp2_ptp_clock_init/fini()`.
- State APIs: `mlxsw_sp1_ptp_init/fini()` and `mlxsw_sp2_ptp_init/fini()`.
- Packet APIs: generation-specific receive/transmitted functions, plus Spectrum-1 `mlxsw_sp1_ptp_got_timestamp()`.
- Hwtstamp APIs: generation-specific get/set functions and ts-info functions.
- `struct mlxsw_sp1_ptp_state` owns an unmatched packet/timestamp rhltable, lock, GC work, and cycle counter.
- `struct mlxsw_sp2_ptp_state` owns a global port-enabled refcount, global hwtstamp config, and mutex.
- `struct mlxsw_sp1_ptp_unmatched` stores either an SKB or timestamp until its matching piece arrives.
- `struct mlxsw_sp1_ptp_clock` wraps a cyclecounter/timecounter around hardware free-running counter registers.

## Control Flow
Spectrum-1 clock init configures a software timecounter over hardware FRC registers, schedules overflow work, and registers a PTP clock. Adjustments update both software timecounter state and MTUTC hardware; settime programs the next-second event through MTPPS/MTUTC. Spectrum-2 uses hardware UTC registers directly, initializes UTC to zero, and registers a PTP clock whose adjtime/adjfreq/settime operations write MTUTC.

Spectrum-1 packet timestamping receives packets and timestamps independently. Packets are parsed for PTP domain/message/sequence and matched with timestamps in an rhltable keyed by local port, direction, message type, domain, and sequence. If both pieces arrive, the timestamp is converted to ns and attached to the SKB or TX completion. A delayed GC releases unmatched entries and counts packet/timestamp GC events.

Hwtstamp configuration differs by generation. Spectrum-1 computes global MTPPPC message-type masks by OR-ing all port requests, adjusts parsing depth when timestamping becomes globally active/inactive, and configures a PTP shaper per supported speed. Spectrum-2 enables/disables global MTPCPC trapping when the first port is enabled or the last is disabled and requires ingress and egress timestamping to be enabled/disabled together.

## Dependencies
The file depends on Linux PTP clock kernel APIs, clocksource/timecounter APIs, PTP packet classification, net timestamping enums, rhashtable/rhltable, SKB timestamp helpers, and mlxsw registers MTUTC, MTPPS, MTPTPT, MOGCR, MTPPPC, QPSC, QEEC, and MTPCPC. It also uses mlxsw core FRC/UTC reads, parsing depth, port arrays, and TX/RX listener helpers.

## Integration Points
- The main Spectrum driver selects generation-specific clock/state/packet/hwtstamp operations declared in the header.
- Trap routing is configured so event message types go to PTP0 and other message types go to PTP1.
- RX/TX data paths call generation-specific packet handlers to attach timestamps before delivering packets or completing TX timestamp requests.
- Ettool stats include Spectrum-1 GC counters for unmatched packets and timestamps.

## Risks
- Spectrum-1 matching is race-prone by design because packets and timestamps arrive separately; lock, RCU, list length cap, and GC behavior are all correctness-critical.
- Spectrum-1 global MTPPPC state is derived from all ports; failure during parsing-depth changes or mask updates can affect other ports.
- Spectrum-2 stores one global hwtstamp config even though ports are refcounted; per-port user expectations must align with the hardware-wide configuration.
- CQE timestamps on Spectrum-2 contain only low seconds bits and nanoseconds; reconstruction depends on current UTC and wrap handling.
- PTP support is conditional in the header, so call sites must tolerate stubs when `CONFIG_PTP_1588_CLOCK` is not reachable.

## Test/Build Signals
- Build should cover both PTP-enabled and PTP-disabled configurations.
- Tests should exercise PHC get/set/adjfreq/adjtime, Spectrum-1 packet-before-timestamp and timestamp-before-packet matching, unmatched GC stats, hwtstamp filter acceptance/rejection, parsing depth transitions, shaper updates on speed changes, Spectrum-2 CQE timestamp reconstruction, and first-port/last-port enable-disable paths.
