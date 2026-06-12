# Research: sources/linux/net/sched/sch_mqprio_lib.c

## Purpose

`sch_mqprio_lib.c` provides shared validation and conversion helpers for mqprio-style traffic-class configuration. It is used by `mqprio` and related schedulers that consume `struct tc_mqprio_qopt`.

## Important APIs/Data Structures

- `mqprio_validate_qopt()` validates traffic-class counts and priority-to-TC mappings.
- `mqprio_qopt_reconstruct()` rebuilds a `tc_mqprio_qopt` from a netdevice's current TC state.
- `mqprio_fp_to_offload()` converts per-TC express/preemptible values into the `preemptible_tcs` bitmask used by offload requests.
- Internal helpers are `intervals_overlap()` and `mqprio_validate_queue_counts()`.

## Control Flow

Validation first ensures `num_tc` is within `TC_MAX_QUEUE`, then checks each priority map entry against `num_tc`. If queue-count validation is requested, each TC must have at least one queue, queue ranges must fit inside `dev->real_num_tx_queues`, and overlapping ranges are rejected unless explicitly allowed.

Reconstruction reads `netdev_get_num_tc()`, copies `dev->prio_tc_map`, and fills each TC's queue count and offset from `dev->tc_to_txq`.

Frame-preemption conversion scans all possible TCs and sets a bit for each entry marked `TC_FP_PREEMPTIBLE`.

## Dependencies

- Netdevice traffic-class state in `struct net_device`.
- Traffic-control ABI structs and constants from `<net/pkt_sched.h>`.
- Netlink extack helpers for human-readable validation errors.
- Export symbols are plain GPL exports, allowing use by other scheduler modules.

## Integration Points

- Included by `sch_mqprio.c` through `sch_mqprio_lib.h`.
- Description notes sharing with `taprio`, so this file is a cross-qdisc contract point for mqprio-compatible qopts.
- Offload requests consume the `preemptible_tcs` bitmask produced here.

## Risks

- Queue intervals are half-open `[offset, offset + count)`, so any caller assuming inclusive ranges can introduce off-by-one errors.
- Allowing overlapping TX queues is caller-controlled; misuse can configure conflicting TC ranges.
- `num_tc == 0` allows the priority-map loop to reject all nonzero mappings but may still need caller-level semantics.
- Reconstruction reflects current device state, not necessarily the original userspace request if hardware adjusted queue counts.

## Test/Build Signals

- Unit-style validation can cover zero queue counts, out-of-range offsets, overlapping ranges, and invalid priority maps.
- Integration tests should compare `mqprio_qopt_reconstruct()` output after `netdev_set_num_tc()` and `netdev_set_tc_queue()`.
- Build should export `mqprio_validate_qopt`, `mqprio_qopt_reconstruct`, and `mqprio_fp_to_offload`.
