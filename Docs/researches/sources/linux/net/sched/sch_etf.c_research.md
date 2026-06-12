# Research: sources/linux/net/sched/sch_etf.c

## Purpose

`sch_etf.c` implements the Earliest TxTime First qdisc. It orders packets by `skb->tstamp`, validates socket txtime metadata, schedules dequeue through a watchdog before transmit time, optionally rewrites timestamps in deadline mode, and can enable hardware ETF offload.

## Important APIs/Data Structures

- `struct etf_sched_data` stores offload/deadline/skip-socket-check flags, clock id, queue index, delta, last sent txtime, cached rb-tree root, watchdog, and clock getter.
- `validate_input_params()` enforces supported clock and delta rules.
- `is_packet_valid()` checks socket txtime state, clock id, deadline mode, timestamp not in the past, and nondecreasing txtime relative to `last`, unless socket checks are skipped.
- `etf_enqueue_timesortedlist()` inserts packets into an rb-tree sorted by txtime.
- `etf_dequeue_timesortedlist()` drops expired packets, dequeues eligible packets in the `[txtime - delta, txtime]` window, and handles deadline mode.
- `report_sock_error()` queues txtime errors to the originating socket error queue when requested.
- `etf_enable_offload()` and `etf_disable_offload()` call `ndo_setup_tc(..., TC_SETUP_QDISC_ETF, ...)`.

## Control Flow

`etf_init()` requires `TCA_ETF_PARMS`, validates the options, records the hardware TX queue, optionally enables offload, saves delta/clock/flags, selects a clock getter, and initializes a qdisc watchdog for that clock. Enqueue rejects invalid packets with socket error reporting, inserts valid packets into the cached rb-tree, updates backlog/qlen, and resets the watchdog to the earliest packet's `txtime - delta`.

Dequeue peeks the earliest packet. If it has expired, `timesortedlist_drop()` walks and drops all expired packets while reporting missed txtime errors. In deadline mode, the earliest valid packet is removed immediately and its timestamp is changed to `now`. Otherwise, ETF only removes the packet when `now` is after `txtime - delta`; if not yet eligible, it returns `NULL` and keeps the watchdog armed. Reset clears the tree, cancels the watchdog, resets the generic qdisc queue, and clears `last`. Destroy cancels the watchdog and disables offload.

## Dependencies

The file depends on rb-tree skb nodes, qdisc watchdogs with explicit clock ids, POSIX clock constants, socket txtime fields and error queues, netdevice `ndo_setup_tc`, `TC_SETUP_QDISC_ETF`, netlink parsing, and qdisc stats helpers.

## Integration Points

- Userspace configures ETF through `TCA_ETF_PARMS` with `clockid`, `delta`, and flags.
- Applications integrate by setting socket txtime options so packets carry a compatible timestamp and clock id.
- Drivers integrate ETF offload through `ndo_setup_tc`.
- The qdisc core integrates through `etf_qdisc_ops`, watchdog scheduling, and rb-tree-backed enqueue/dequeue.

## Risks

- This implementation validates only `CLOCK_TAI` in `validate_input_params()`, even though the clock switch contains other clock ids; option validation controls reachable behavior.
- The skb rbnode overlays skb list fields, so removal/drop paths must reset `next`, `prev`, and `dev` before freeing or transmitting.
- Socket error reporting clones skbs in atomic context and can fail silently if allocation or queueing fails.
- Timestamp ordering rejects packets earlier than `last`; deadline and nondeadline modes must preserve monotonic transmit expectations.
- Offload enable/disable state must match qdisc lifetime or drivers may retain stale ETF setup.

## Test/Build Signals

- Build signal is successful compilation with socket txtime, rb-tree, qdisc watchdog, and ETF offload definitions.
- Runtime tests should cover invalid/missing parameters, valid `CLOCK_TAI`, negative delta rejection, socket check failures, skip-socket-check mode, deadline mode, expired packet drops, watchdog wakeups, and reset/destroy cleanup.
- Offload tests should verify expected `ndo_setup_tc` calls and errors on unsupported devices.
- Observability signals include `tc qdisc show` dumping flags/delta/clockid, overlimit counters for missed txtime drops, and socket error queue reports when enabled.
