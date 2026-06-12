# Research: sources/linux/net/sched/sch_plug.c

## Purpose

`sch_plug.c` implements the `plug` qdisc, which buffers output until explicit netlink commands release one epoch or release indefinitely. It supports checkpoint/output-commit workflows where traffic must be held until an external consistency point is acknowledged.

## Important APIs/Data Structures

- `struct plug_sched_data` tracks `unplug_indefinite`, `throttled`, byte `limit`, packet counts for current and last epochs, and the count currently allowed for release.
- `plug_enqueue()` enforces byte backlog limit and counts packets in the current epoch when not indefinitely unplugged.
- `plug_dequeue()` blocks while throttled and releases either all packets or a bounded number from `pkts_to_release`.
- `plug_change()` handles `TCQ_PLUG_BUFFER`, `TCQ_PLUG_RELEASE_ONE`, `TCQ_PLUG_RELEASE_INDEFINITE`, and `TCQ_PLUG_LIMIT`.

## Control Flow

Initialization sets epoch counters to zero, defaults the limit from device TX queue length times MTU unless supplied by userspace, and starts throttled.

Enqueue accepts packets while backlog plus skb length is within the byte limit. If buffering is active it increments `pkts_current_epoch`; if indefinitely unplugged it behaves as pass-through from the counting perspective.

`TCQ_PLUG_BUFFER` closes the current epoch by moving `pkts_current_epoch` into `pkts_last_epoch`, resets current count, and re-enters throttled buffering if transitioning from indefinite release. `TCQ_PLUG_RELEASE_ONE` adds the last complete epoch to `pkts_to_release`, unthrottles, and schedules the queue. `TCQ_PLUG_RELEASE_INDEFINITE` clears epoch counters, unthrottles permanently until the next buffer command, and schedules the queue.

## Dependencies

- Basic qdisc queue tail/head helpers and qdisc reset.
- Netdevice queue scheduling through `netif_schedule_queue()`.
- Traffic-control ABI `struct tc_plug_qopt` and `TCQ_PLUG_*` actions.

## Integration Points

- Registers qdisc id `plug`.
- Userspace controls state only through qdisc change messages; there are no class operations or child qdiscs.
- Used as a queueing primitive for systems that coordinate packet release with external checkpoints.

## Risks

- Epoch counts are packet counts, while the queue limit is bytes; both must stay coherent with qdisc queue state.
- Repeated `TCQ_PLUG_BUFFER` commands overwrite `pkts_last_epoch`, so command ordering matters.
- `pkts_to_release` can grow by repeated release-one commands; overflow is theoretically possible with extreme command patterns.
- In indefinite mode newly arriving packets are not counted toward epochs until buffering resumes.

## Test/Build Signals

- Functional tests should enqueue while throttled, confirm no dequeue, send release-one, and observe exactly one epoch released.
- Indefinite release should drain all queued packets and allow new packets through until a buffer command.
- Limit changes should affect future enqueues and drop packets over the byte limit.
- Build coverage is straightforward: the qdisc has no optional classifier or offload dependencies.
