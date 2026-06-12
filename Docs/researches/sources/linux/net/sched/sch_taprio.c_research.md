# Research: sources/linux/net/sched/sch_taprio.c

## Purpose

`sch_taprio.c` implements the Time Aware Priority qdisc for IEEE 802.1Qbv-style gate control. It schedules traffic classes according to a gate control list, supports software scheduling, txtime-assist mode, and full hardware offload through `ndo_setup_tc`.

## Important APIs/Data Structures

- `struct sched_entry` is one gate control list entry: gate mask, interval, command, end time, next txtime, per-TC gate close times, and atomic budgets.
- `struct sched_gate_list` holds the admin or operational schedule, including entries, base/cycle times, cycle extension, maximum open durations, and queue max SDU data.
- `struct taprio_sched` is qdisc private state: child qdiscs per TX queue, flags, clock mapping, offload state, current/admin/oper schedules under RCU, hrtimer, per-TC queue cursors, max SDU/frame-preemption settings, and txtime delay.
- `taprio_enqueue()`, `taprio_dequeue()`, `advance_sched()`, `taprio_change()`, `taprio_init()`, `taprio_attach()`, `taprio_graft()`, `taprio_dump()`, and `taprio_dump_stats()` are the main qdisc operations.
- `taprio_offload_alloc()`, `taprio_offload_get()`, `taprio_offload_free()`, `taprio_enable_offload()`, and `taprio_disable_offload()` bridge software schedules to device offload.

## Control Flow

Initialization requires a root qdisc on a multiqueue device. It creates a child `pfifo` qdisc for each TX queue, initializes the hrtimer and schedule pointers, defaults all frame-preemption entries to express, detects driver mqprio behavior, and delegates option parsing to `taprio_change()`.

`taprio_change()` parses mqprio mapping, flags, TC entries, schedule entries, cycle/base times, clock id, max SDU, frame preemption, and txtime delay. It rejects incompatible flags, disallows traffic mapping changes once a schedule exists, configures device traffic classes, computes link-speed-based picoseconds per byte, derives dynamic max SDU constraints, enables or disables full offload, and installs the new admin schedule under qdisc/current-entry locks. Software mode starts an hrtimer; txtime-assist mode derives skb timestamps instead of doing gate-driven dequeue; full offload hands the schedule to hardware and promotes schedule pointers for dump visibility.

Enqueue selects the child qdisc from `skb_get_queue_mapping()`. It rejects packets that exceed queue max SDU unless GSO segmentation can produce acceptable segments. For full sockets with `SOCK_TXTIME`, it validates the user timestamp against the current schedule. In txtime-assist mode, it computes `skb->tstamp` from the schedule and configured delay. Accepted packets are enqueued into the child while root backlog/length are updated.

Dequeue is only used outside full offload. It reads the current schedule entry under RCU; before the first entry starts all gates are treated as open. Depending on detected mqprio behavior, it either prioritizes traffic classes with per-TC TXQ round-robin or falls back to TXQ-index priority. Each candidate skb is checked against gate masks, guard bands, and per-entry budgets before dequeue.

`advance_sched()` runs from the hrtimer. It promotes admin schedules when their base time is reached, computes entry end times and gate close times, resets budgets, restarts cycles, and schedules the next timer expiry. Dumps reconstruct mqprio options, report operational/admin schedules, per-TC max SDU/preemption, and optional driver offload stats.

## Dependencies

This file depends on qdisc core, multiqueue netdev APIs, mqprio helpers, hrtimers, RCU, netdevice notifiers, ethtool link/timestamp information, frame preemption support, netlink nested attribute parsing, qdisc child grafting, skb GSO segmentation, and `ndo_setup_tc` commands for `TC_SETUP_QDISC_TAPRIO`.

## Integration Points

The qdisc is registered as `"taprio"` with `MODULE_ALIAS_NET_SCH("taprio")`. It attaches as a root qdisc and either grafts itself to each device TX queue in software mode or grafts children directly in full-offload mode. Drivers integrate through `ndo_setup_tc` for capability queries, schedule replacement/destruction, and stats. A netdevice notifier recomputes link-speed timing and max SDU when the device comes up or changes. The exported offload reference helpers let drivers retain offload objects safely.

## Risks

Clock handling is mode-sensitive: full offload forbids a software `clockid` and requires a device PTP clock, while software modes require a static clock id that cannot change after start. Gate timing depends on link-speed estimates and optional size-table overhead; missing `stab` can make frame length estimates inaccurate. Schedule changes are split across qdisc lock, current-entry lock, and RCU, so lifetime mistakes can expose freed schedules. Full offload, txtime assist, and software dequeue have distinct paths; changes must preserve all three. Hardware with broken mqprio ordering is handled by static keys and per-instance detection, which affects dequeue fairness.

## Test/Build Signals

Build signals include successful compilation with traffic control, mqprio, ethtool, hrtimer, and offload types available. Runtime signals include rejection of non-root or single-queue attachment, netlink validation errors for bad intervals/cycle times/flags/clock ids, successful `tc qdisc ... taprio` dumps showing priomap and schedules, hrtimer advancement of software schedules, correct packet drops for closed gates or oversized SDUs, txtime assignment in assist mode, and driver `ndo_setup_tc` calls for full offload replace/destroy/stats.
