# Research: sources/linux/net/sched/sch_cbs.c

## Purpose

`sch_cbs.c` implements the Credit Based Shaper qdisc for time-sensitive networking. It shapes a single child qdisc in software according to IEEE 802.1Q credit rules or delegates shaping to hardware through `TC_SETUP_QDISC_CBS`.

## Important APIs/Data Structures

- `struct cbs_sched_data` stores offload state, TX queue index, atomic port rate, last transmit timestamp, current credits, credit bounds, send/idle slopes, watchdog, function pointers for software/offload enqueue/dequeue, the child qdisc, and a global list node.
- `cbs_enqueue_soft()` and `cbs_dequeue_soft()` implement software CBS behavior.
- `cbs_enqueue_offload()` and `cbs_dequeue_offload()` bypass credit shaping while hardware handles it.
- `timediff_to_credits()`, `delay_from_credits()`, and `credits_from_len()` are the core credit math helpers.
- `cbs_change()` parses mandatory `TCA_CBS_PARMS` and switches between software and offload mode.
- `cbs_class_ops` exposes the single child qdisc as class `1` and supports grafting/replacing it.
- `cbs_dev_notifier()` updates port rate on `NETDEV_UP` and `NETDEV_CHANGE`.

## Control Flow

`cbs_init()` requires netlink options, creates a default `pfifo` child qdisc, adds it to the qdisc hash, records the hardware queue index, initializes software callbacks and watchdog, links the instance into `cbs_list`, and applies `cbs_change()`.

Software enqueue stops positive credit accumulation when the qdisc transitions from idle to non-empty, then enqueues into the child and mirrors qlen/backlog into the parent. Software dequeue refuses to send before the previous packet's estimated finish time, accrues idle credits while negative, schedules the watchdog until credits reach zero, dequeues from the child when eligible, subtracts send-slope credits based on packet length and port rate, clamps to `locredit`, and estimates the next finish timestamp.

Offload change calls `ndo_setup_tc(..., TC_SETUP_QDISC_CBS, ...)` to enable or disable hardware CBS. When offloaded, parent enqueue/dequeue simply forward to the child qdisc and rely on the device for shaping. Destroy cancels the watchdog, disables offload, removes the instance from the global notifier list, and drops the child qdisc reference.

## Dependencies

The file depends on ethtool link settings for speed, netdevice notifiers, netdevice `ndo_setup_tc`, `TC_SETUP_QDISC_CBS`, qdisc watchdogs, child qdisc helpers, netlink parsing, `tc_cbs_qopt`, and byte/kbit unit conversions.

## Integration Points

- Userspace configures CBS through `TCA_CBS_PARMS`, including `idleslope`, `sendslope`, `hicredit`, `locredit`, and `offload`.
- Hardware drivers integrate by implementing `ndo_setup_tc` for `TC_SETUP_QDISC_CBS`.
- The child qdisc can be inspected or replaced through class ops as the single leaf class.
- Link-speed changes integrate through `register_netdevice_notifier()` and `cbs_set_port_rate()`.

## Risks

- Port-rate estimation defaults to 10 Mbps if ethtool speed is unavailable; software shaping accuracy depends on that value.
- Credit arithmetic uses signed 64-bit time/rate math and special handling for zero port rate/slope; overflow and division-by-zero behavior must remain guarded.
- Switching offload modes must leave enqueue/dequeue callbacks consistent with hardware state.
- Parent and child qdisc backlog/qlen accounting are manually mirrored and must be updated on every enqueue/dequeue/reset/graft path.
- The global `cbs_list` notifier path assumes instances have valid child qdiscs and is protected by `cbs_list_lock`.

## Test/Build Signals

- Build signal is successful compilation with packet scheduler, ethtool, netevent, and `TC_SETUP_QDISC_CBS` definitions.
- Software tests should verify credit accumulation, watchdog scheduling while credits are negative, no send before estimated prior finish, and correct reset behavior.
- Offload tests should verify `ndo_setup_tc` enable/disable calls, expected errors on unsupported devices, and clean fallback when offload is disabled.
- Stats/class signals include `tc qdisc show`, `tc class show`, child graft replacement, and stable parent/child qlen and backlog under traffic.
