# Research: sources/linux/include/net/gen_stats.h

## Purpose
Declares generic networking statistics dump, aggregation, and rate estimator APIs used by qdisc, classifier, and traffic control components.

## Important APIs/Data Structures
`struct gnet_stats_basic_sync` stores bytes and packets with `u64_stats_sync`. `struct gnet_dump` carries dump state, lock, skb, compatibility fields, app xstats, and legacy `tc_stats`. APIs cover start/copy/finish dump flows, basic and queue aggregation, app stats copying, and estimator create/replace/kill/read.

## Control Flow
Dump users call `gnet_stats_start_copy()` or compatibility start, copy one or more stat classes into the skb, then call `gnet_stats_finish_copy()`. Writers update stats directly only when no parallel readers exist; otherwise they use synchronized update/read helpers. Estimator users create or replace a `net_rate_estimator` tied to basic stats and later read or destroy it.

## Dependencies
Depends on generic stats UAPI structures, socket buffers, rtnetlink, and packet scheduler definitions.

## Integration Points
Used by rtnetlink and tc stats reporting for qdiscs, actions, classes, and estimators. The compatibility fields preserve older `tc_stats` and xstats export formats.

## Risks
Parallel read/write paths require `u64_stats_sync`; direct writes are only safe for non-concurrent stats. Dump start/finish pairing is required to avoid malformed netlink attributes. Estimator pointers are RCU-managed.

## Test/Build Signals
Signals include tc stats dumps, rate estimator replacement, 32-bit build coverage for synchronized 64-bit counters, and netlink attribute validation for basic, queue, app, and rate stats.
