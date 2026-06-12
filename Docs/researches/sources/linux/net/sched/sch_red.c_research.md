# Research: sources/linux/net/sched/sch_red.c

## Purpose

`sch_red.c` implements Random Early Detection, a classful active queue management qdisc that probabilistically drops or ECN-marks packets based on an exponentially weighted average queue size.

## Important APIs/Data Structures

- `struct red_sched_data` stores hard limit, flags/userbits, adaptive timer, RED parameters/variables/stats, child qdisc, and qevents for early drop and mark.
- Helper flag accessors are `red_use_ecn()`, `red_use_harddrop()`, and `red_use_nodrop()`.
- Core callbacks include `red_enqueue()`, `red_dequeue()`, `red_change()`, `red_init()`, `red_destroy()`, `red_dump()`, `red_dump_stats()`, `red_graft()`, and single-child class ops.
- Netlink policy parses RED parameters, stability table, max probability, bitfield flags, and qevent block indices.

## Control Flow

Initialization sets the child to `noop_qdisc`, initializes the adaptive timer, parses nested netlink attributes, applies RED parameters through `__red_change()`, and initializes qevents.

Enqueue calculates average queue size from child backlog, ends idle state if needed, asks `red_action()` whether to pass, probabilistically mark/drop, or hard mark/drop. ECN-capable packets may be marked and passed through qevent handling; otherwise packets are dropped through the early-drop qevent path. Accepted packets are enqueued to the child and root stats are updated.

Dequeue pulls from the child qdisc, updates root stats, and starts an idle period when the child becomes empty. Changes can replace the child with a default bfifo sized by limit, update RED params and flags under tree lock, restart adaptive timers, and issue offload replace.

## Dependencies

- RED core helpers from `<net/red.h>`.
- ECN marking, qdisc child/fifo creation, TC qevent APIs, timers, and netlink bitfield validation.
- Hardware offload through `TC_SETUP_QDISC_RED`.

## Integration Points

- Registers qdisc id `red`.
- Exposes a single child class with class id `1`.
- Offload commands include replace, destroy, stats, xstats, and graft.
- Qevents expose RED early-drop and mark bind points for classifier/action blocks.

## Risks

- RED parameter validation depends on the stability table and `red_check_params()`; invalid thresholds can break average queue behavior.
- `TC_RED_NODROP` changes behavior for non-ECT packets under ECN and must be validated with other flags.
- Adaptive timer must be stopped on destroy and restarted only when requested.
- The listed snapshot contains a duplicated `max_P = nla_get_u32_default(...)` line, which is harmless but a source-quality signal.

## Test/Build Signals

- Functional tests configure min/max thresholds and observe early drops/marks and idle decay.
- ECN tests should compare marking versus dropping with ECN, harddrop, and nodrop flags.
- Qevent tests can attach blocks to mark and early-drop events.
- Offload tests require a driver supporting `TC_SETUP_QDISC_RED` and should validate stats dump paths.
