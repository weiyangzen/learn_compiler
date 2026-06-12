# Research: sources/linux/net/core/gen_stats.c

## Purpose
`gen_stats.c` implements generic networking statistics dumping helpers. It aggregates basic byte/packet counters, queue counters, rate estimator samples, and application-specific stats, then serializes them into netlink TLVs with optional backward-compatible `tc_stats` and xstats output.

## Important APIs/Data Structures
The main state carrier is `struct gnet_dump`, which tracks the output skb, optional parent TLV, optional lock, compatibility fields, copied xstats, and padding attribute. Exported APIs are `gnet_stats_start_copy_compat()`, `gnet_stats_start_copy()`, `gnet_stats_basic_sync_init()`, `gnet_stats_add_basic()`, `gnet_stats_copy_basic()`, `gnet_stats_copy_basic_hw()`, `gnet_stats_copy_rate_est()`, `gnet_stats_add_queue()`, `gnet_stats_copy_queue()`, `gnet_stats_copy_app()`, and `gnet_stats_finish_copy()`.

Important data structures include `struct gnet_stats_basic_sync`, `struct gnet_stats_basic`, `struct gnet_stats_queue`, `struct gnet_stats_rate_est`, `struct gnet_stats_rate_est64`, and legacy `struct tc_stats` compatibility data.

## Control Flow
Dumping starts with `gnet_stats_start_copy_compat()` or `gnet_stats_start_copy()`. The helper initializes `struct gnet_dump`, optionally takes the caller's stats lock with `spin_lock_bh()`, and optionally creates a top-level nest attribute. Copy helpers append individual stats TLVs and update compatibility snapshots when requested.

Basic stats aggregation either sums all possible CPUs from a per-CPU stats area using `u64_stats_fetch_begin/retry()` or reads a shared stats object, using the sync sequence when `running` is true. Copying basic stats emits normal basic stats and, if packet count truncation would occur, emits the 64-bit packet count attribute as well. Rate estimates are read through `gen_estimator_read()`, converted to the legacy 32-bit structure with saturation for bps, and optionally emitted as 64-bit stats if needed.

Queue stats aggregation sums per-CPU or shared queue stats, then overrides `qlen` from the current queue length argument. Application stats may be duplicated into `d->xstats` for legacy output. `gnet_stats_finish_copy()` fixes the parent TLV length, emits compatibility TLVs, releases the optional lock, and frees any duplicated xstats.

## Dependencies
This file depends on netlink attribute writing, skb tail accounting, traffic-control stats types, `u64_stats` helpers, per-CPU iteration, `gen_estimator_read()`, spinlocks, and GFP_ATOMIC allocation for xstats snapshots.

## Integration Points
Traffic control qdiscs, classifiers, actions, and other networking components use these helpers to report stats to rtnetlink consumers. `gen_estimator.c` provides the rate samples consumed here. The compatibility path keeps older `tc_stats` and xstats users working while also emitting modern nested attributes.

## Risks
Most error paths intentionally release the stats lock and clear xstats, so callers must stop using the dump handle after a `-1` return. A wrong `running` flag can either miss seqcount protection or perform unnecessary retries. Per-CPU aggregation over all possible CPUs can be expensive in large systems. Compatibility snapshots may diverge from new TLVs if new stats fields are added without updating the legacy mapping.

## Test/Build Signals
Build signals include exported symbols and use by traffic-control code. Runtime validation should exercise insufficient skb room, compatibility and non-compatibility dumping, basic stats with and without per-CPU counters, hardware basic stats, 64-bit packet/rate overflow cases, queue stat aggregation, app xstats duplication failures, and lock release on every error path.
