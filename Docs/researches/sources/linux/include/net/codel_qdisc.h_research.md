# Research: sources/linux/include/net/codel_qdisc.h

## Purpose
`codel_qdisc.h` provides the qdisc-specific skb control-block layout and helpers needed by CoDel queueing disciplines to store enqueue timestamps.

## Important APIs/data structures
The central structure is `struct codel_skb_cb` with `enqueue_time` and `mem_usage`. Helpers are `get_codel_cb`, `codel_get_enqueue_time`, and `codel_set_enqueue_time`.

## Control flow
On enqueue, qdisc code calls `codel_set_enqueue_time` to stamp the skb with the current CoDel clock. During dequeue, CoDel code retrieves the timestamp through the callback path, typically backed by `codel_get_enqueue_time`.

## Dependencies
It depends on `net/codel.h`, `net/pkt_sched.h`, qdisc skb private control blocks, and `qdisc_cb_private_validate`.

## Integration points
This header bridges generic CoDel delay calculations with Linux qdisc skb metadata. Qdiscs using CoDel must reserve enough private `cb[]` space for `struct codel_skb_cb`.

## Risks
Misusing skb control-block space can corrupt qdisc metadata. Failing to stamp enqueue time makes sojourn delay invalid. `mem_usage` consumers must keep it consistent with qdisc memory accounting.

## Test/build signals
Compile-time validation comes from qdisc users and `qdisc_cb_private_validate`. Runtime signals include correct enqueue-to-dequeue delay measurement in CoDel-based qdiscs.
