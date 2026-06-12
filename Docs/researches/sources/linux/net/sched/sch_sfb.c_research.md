# Research: sources/linux/net/sched/sch_sfb.c

## Purpose

`sch_sfb.c` implements Stochastic Fair Blue, an active queue management qdisc that hashes flows into multiple bins, adjusts per-bin marking probabilities, and penalizes likely nonresponsive flows.

## Important APIs/Data Structures

- `struct sfb_bucket` stores virtual queue length and marking probability for a bin.
- `struct sfb_bins` stores one perturbation key and the level-by-bucket matrix.
- `struct sfb_sched_data` stores child qdisc, filter block/list, rehash timing, bin and probability parameters, penalty token bucket, active slot, double-buffering state, two bin sets, and stats.
- `struct sfb_skb_cb` stores per-packet hashes for one or two bin slots so qlens can be decremented on dequeue.
- Core callbacks are `sfb_enqueue()`, `sfb_dequeue()`, `sfb_change()`, `sfb_init()`, `sfb_reset()`, `sfb_destroy()`, `sfb_dump()`, and `sfb_dump_stats()`.

## Control Flow

Initialization gets a root filter block, starts with `noop_qdisc`, and applies default or user options through `sfb_change()`. Change creates a default `pfifo` child, swaps it under tree lock, sets rehash/warmup/bin/probability/penalty settings, resets bins, and initializes perturbation keys.

Enqueue enforces the hard queue limit, handles periodic hash perturbation and warmup double-buffering, classifies via external filters or internal skb hash, computes the minimum queue length and marking probability across all levels, updates bin probabilities, drops when bins exceed maximum, rate-limits inelastic flows with saturated probability, otherwise probabilistically ECN-marks or drops. Accepted packets are enqueued to the child and their bin qlens are incremented.

Dequeue pulls from the child, updates root stats, and decrements all bins recorded in the packet control block. Stats dump computes max qlen, max probability, and average probability from active bins.

## Dependencies

- SipHash/random perturbation, skb hash helpers, ECN marking, TC classifiers/actions, qdisc child/fifo APIs, and gnet app stats.
- Traffic-control ABI `struct tc_sfb_qopt` and `tc_sfb_xstats`.

## Integration Points

- Registers qdisc id `sfb`.
- Exposes one child qdisc class, plus a root filter block.
- External classifiers can provide a classid salt for hashing; otherwise skb hash is used.
- Default options match the SFB Blue-inspired parameters embedded in `sfb_default_ops`.

## Risks

- Packet control block stores bin hashes; any child qdisc or path that corrupts qdisc private cb data would break qlen accounting.
- Rehash double-buffering requires decrementing hashes from both slots for packets enqueued during warmup.
- The penalty token bucket intentionally lets some inelastic traffic pass; misconfigured rate/burst changes fairness dramatically.
- Several class ops return `-ENOSYS`, so userspace class manipulation beyond the single child is unsupported.
- The listed snapshot has an extra closing brace after `sfb_classify()`, a build risk in this corpus copy.

## Test/Build Signals

- Build should catch the extra brace in the listed snapshot if present.
- Functional tests should configure SFB, send multiple flows, and observe ECN marks, early drops, penalty drops, and bucket drops.
- Rehash tests should verify stable dequeue accounting through warmup and slot swaps.
- Filter tests should verify external classifier classids affect SFB hashing.
