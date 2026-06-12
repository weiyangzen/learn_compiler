# Research: sources/linux/net/sched/sch_choke.c

## Purpose

`sch_choke.c` implements CHOKe, a stateless active queue management qdisc derived from RED. It uses RED average queue thresholds and randomly compares incoming packets against queued packets, dropping both when they appear to belong to the same flow.

## Important APIs/Data Structures

- `struct choke_sched_data` stores RED parameters/variables, CHOKe stats, queue limit, flags, ring-buffer head/tail, table mask, and an array of skb pointers that can contain holes.
- `struct choke_skb_cb` caches flow-key digests in the qdisc skb control block for flow comparisons.
- `choke_enqueue()` is the main CHOKe/RED admission path.
- `choke_dequeue()` removes the head packet and updates RED idle state when empty.
- `choke_change()` parses `TCA_CHOKE_PARMS`, `TCA_CHOKE_STAB`, and optional `TCA_CHOKE_MAX_P`, validates RED parameters, allocates/resizes the random-access skb table, and updates RED state under the tree lock.
- `choke_dump()` and `choke_dump_stats()` export configuration and xstats.

## Control Flow

Initialization is just `choke_change()` with mandatory options. Enqueue computes the RED average queue length, exits idle mode if needed, and admits immediately while under the minimum threshold. Above the minimum threshold, it randomly peeks a queued packet, compares flow digests with the new packet, and if they match, drops the queued packet and the new packet. If the average exceeds the maximum threshold, it hard-drops or ECN-marks depending on flags. Between thresholds, RED probability decides whether to drop/mark. Finally, the packet is appended to the ring if under `limit`, otherwise it is tail-dropped.

Dequeue returns the first non-hole skb at the head, updates backlog and byte stats, and starts the RED idle period when the queue becomes empty. Table resize compacts old queued packets into the new table and drops overflow packets, propagating backlog reduction. Reset walks the ring, drops queued packets, clears the table, resets head/tail, and restarts RED variables.

## Dependencies

The file depends on RED helpers (`red_calc_qavg`, `red_check_params`, `red_set_parms`, `red_mark_probability`, idle helpers), ECN helpers, flow dissector and `flow_keys_digest`, qdisc stats/drop helpers, netlink parsing, random number generation, and `kvzalloc_objs`/`kvfree` for the skb table.

## Integration Points

- Userspace configures CHOKe through RED-compatible `tc_red_qopt` attributes plus the RED stability table.
- It registers as qdisc kind `"choke"` through `register_qdisc()`.
- Flow comparison integrates with Linux skb flow dissection rather than external classifiers, though the file comments describe minimal class/filter visibility.
- ECN marking integrates through `INET_ECN_set_ce()` when `TC_RED_ECN` is configured.

## Risks

- The queue array intentionally contains holes after random drops; head/tail cleanup must maintain correct ring behavior.
- Random selection retries only a few times and then falls back to head, which is part of the algorithm's practical behavior and should not be treated as an invariant violation.
- `choke_drop_by_idx()` updates parent backlog through `qdisc_tree_reduce_backlog()` while `choke_enqueue()` also returns congestion signals; accounting changes need careful review.
- RED parameter validation depends on both netlink parameters and the stability table.
- Flow digest caching uses qdisc control-block space; adding other skb CB consumers would need size validation.

## Test/Build Signals

- Build signal is successful compilation with RED, ECN, and flow dissector helpers.
- Runtime tests should cover valid and invalid RED/CHOKe options, queue resize, ECN mark vs harddrop flags, average-threshold behavior, and overlimit tail drops.
- Stats signals include `early`, `marked`, `pdrop`, and `matched` counters changing under congestion and same-flow pressure.
- Reset/destroy tests should show no leaked queued skbs and no stale table contents.
