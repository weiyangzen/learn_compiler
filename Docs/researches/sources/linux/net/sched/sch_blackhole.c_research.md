# Research: sources/linux/net/sched/sch_blackhole.c

## Purpose

`sch_blackhole.c` implements the minimal `blackhole` qdisc. It accepts packets at the enqueue API boundary, immediately drops them, reports success with bypass semantics, and never dequeues a packet.

## Important APIs/Data Structures

- `blackhole_enqueue()` calls `qdisc_drop()` and returns `NET_XMIT_SUCCESS | __NET_XMIT_BYPASS`, signaling that the caller should treat the packet as handled without queue congestion backoff.
- `blackhole_dequeue()` always returns `NULL`.
- `blackhole_qdisc_ops` registers qdisc id `"blackhole"` with no private state and only enqueue/dequeue/peek callbacks.
- `blackhole_init()` registers the qdisc with `register_qdisc()` at `device_initcall` time.

## Control Flow

Initialization registers the qdisc ops. When a packet enters the qdisc, `blackhole_enqueue()` drops it through normal qdisc drop accounting/free-list handling and returns success bypass. Dequeue and peek use the same `blackhole_dequeue()` function and always indicate no packet is available.

## Dependencies

The file includes only basic kernel, skb, and packet scheduler headers. It depends on `qdisc_drop()`, `struct Qdisc_ops`, `register_qdisc()`, and the scheduler core's interpretation of `NET_XMIT_SUCCESS` plus `__NET_XMIT_BYPASS`.

## Integration Points

- Userspace can select it as `kind blackhole` once registered.
- It plugs into the generic qdisc framework through `blackhole_qdisc_ops`.
- Drop freeing/accounting is delegated to the generic qdisc drop path via the `to_free` list.

## Risks

- The qdisc deliberately reports successful enqueue even though the packet was dropped; callers and tests must account for this special bypass behavior.
- There is no module exit path in this file because it uses `device_initcall`; converting it to a loadable module style would need unregister handling.
- It has no queue state, so any future stats expectations must come from core qdisc drop accounting rather than private counters.

## Test/Build Signals

- Build signal is successful compilation and linking with `register_qdisc()` and qdisc core symbols available.
- Runtime signal is that `tc qdisc add ... blackhole` succeeds and transmitted packets disappear without later dequeue.
- Stats should show drops through qdisc accounting while `dequeue`/`peek` remain empty.
