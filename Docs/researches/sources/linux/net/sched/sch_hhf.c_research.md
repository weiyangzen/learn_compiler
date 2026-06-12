# Research: sources/linux/net/sched/sch_hhf.c

## Purpose
`sch_hhf.c` implements the Heavy-Hitter Filter qdisc. It detects sustained large flows with a multi-stage filter, classifies them as heavy hitters, and schedules heavy-hitter and non-heavy-hitter buckets with weighted DRR so short or low-volume traffic receives a larger share.

## Important APIs/Data Structures
`struct hhf_sched_data` is qdisc private state. It contains two WDRR buckets, a siphash perturbation key, quantum and drop counters, exact-match heavy-hitter flow table, flow-table limits/stats, four multi-stage filter arrays plus valid-bit maps, new/old bucket lists, and configurable HHF thresholds.

`struct hh_flow_state` stores exact-match state for a detected heavy hitter: hash id, last-hit timestamp, and collision-chain node.

`struct wdrr_bucket` stores bucket head/tail skb pointers, active bucket list node, and deficit. Two buckets exist: heavy hitter and non-heavy hitter.

## Control Flow
Initialization sets packet limit to 1,000, MTU quantum, random perturbation, default reset/admit/evict/weight parameters, applies optional netlink changes, allocates the exact-match flow table, allocates filter arrays and valid-bit maps, and initializes WDRR buckets.

Classification refreshes filter valid bits when the reset timeout expires, hashes the skb flow id with perturbation, checks the exact heavy-hitter table, and if absent feeds the packet length into four derived filter positions. If all counters exceed the admit threshold, it allocates or reuses a heavy-hitter flow entry and returns the heavy bucket. Otherwise it conservatively updates counters and returns the non-heavy bucket.

Enqueue appends the packet to the chosen bucket, updates backlog, activates an idle bucket on new or old list, assigns weighted deficit, and enforces the qdisc packet limit. When over limit, `hhf_drop()` preferentially drops from the heavy-hitter bucket.

Dequeue prefers new buckets, then old buckets, applies weighted deficit refill, removes empty buckets, and updates qdisc byte/backlog stats. Heavy hitters use weight 1; non-heavy hitters use configurable `hhf_non_hh_weight`.

## Dependencies
The file depends on qdisc core APIs, skb hash perturbation, siphash key generation, jiffies-based time, vmalloc allocation helpers, socket/skb headers, and netlink option parsing.

## Integration Points
The qdisc registers as `hhf` and module alias `net-sch-hhf`. It accepts `TCA_HHF_*` attributes for backlog limit, quantum, heavy-hitter table limit, reset timeout, admit bytes, evict timeout, and non-heavy-hitter weight.

Stats are exposed through `tc_hhf_xstats`, including overlimit drops and heavy-hitter table counts.

## Risks
The multi-stage filter has intended false positives but no false negatives under its model; tuning reset timeout and admit bytes changes classification behavior materially. Heavy-hitter table allocation is bounded, and allocation failures or table overlimit force traffic into the non-heavy bucket.

Time arithmetic uses jiffies and custom wrap-safe comparison. Bucket scheduling only has two buckets, so fairness is between classes of traffic rather than individual flows. Limit drops preferentially remove heavy-hitter traffic; if classification is wrong, innocent traffic can be penalized.

## Test/Build Signals
Build signals include successful qdisc registration and allocation paths compiling with siphash/skb hash helpers. Runtime signals include `tc qdisc add ... hhf`, correct rejection of zero or overflowing quantum/weight products, transition of sustained flows into the heavy bucket, periodic filter reset, idle heavy-hitter eviction, preferential heavy-bucket drops under limit pressure, WDRR weight effect, and `tc -s` counters for drop_overlimit, hh_overlimit, hh_tot_count, and hh_cur_count.
