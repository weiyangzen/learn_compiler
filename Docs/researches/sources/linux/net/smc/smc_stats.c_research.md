# Research: sources/linux/net/smc/smc_stats.c

## Purpose

`smc_stats.c` owns allocation, teardown, aggregation, and netlink export of SMC statistics. It reports per-network-namespace SMC-D and SMC-R counters for connection success, payload sizes, RMB sizes and pressure, byte counts, and fallback reasons.

## Important APIs and Data Structures

- `smc_stats_init()` allocates `net->smc.fback_rsn` and per-CPU `struct smc_stats`.
- `smc_stats_exit()` frees the namespace statistics resources.
- `smc_nl_get_stats()` aggregates all possible CPUs into a temporary `struct smc_stats` and emits `SMC_NETLINK_GET_STATS`.
- `smc_nl_get_fback_stats()` dumps client and server fallback reason arrays protected by `net->smc.mutex_fback_rsn`.
- Helper emitters fill nested netlink attributes for RMB counters, buffer-size histograms, and per-technology counters.

## Control Flow

Namespace initialization allocates fallback reason storage and per-CPU counters. Fast-path statistic updates happen through macros in `smc_stats.h`; this file is mainly the reader/export side.

For a stats netlink dump, `smc_nl_get_stats()` emits only one multipart element. It creates a nested `SMC_GEN_STATS` attribute, sums every `u64` field from each per-CPU stats object into a zeroed aggregate, emits SMC-D and SMC-R nested technology blocks, then appends handshake error totals.

Fallback stats dumping iterates over fixed-size server and client arrays. `cb_ctx->pos[]` tracks index, client/server side progress, and whether global fallback totals have already been included so multipart dumps can resume after skb space exhaustion.

## Dependencies

The file depends on generic netlink attribute construction, SMC netlink family definitions, per-CPU allocation/access, namespace-owned `net->smc` state, and fallback reason counters populated by other SMC handshake paths.

## Integration Points

SMC netlink command handlers call `smc_nl_get_stats()` and `smc_nl_get_fback_stats()`. SMC namespace lifecycle calls `smc_stats_init()` and `smc_stats_exit()`. Fast-path TX/RX and handshake code update the exported structures through macros declared in `smc_stats.h`.

## Risks

The aggregation assumes `struct smc_stats` consists of `u64` fields for summing; adding non-`u64` fields to that struct would break the simple loop. Netlink emission must keep attribute nesting balanced on every error path. Fallback reason iteration uses callback positions and can skip or duplicate entries if position updates change incorrectly. Counter reads are unsynchronized per-CPU snapshots, so consumers should expect approximate live values.

## Test and Build Signals

Build signals include `CONFIG_SMC` and generic netlink support. Runtime validation should exercise netlink stats dumps before and after traffic, across CPUs, after namespace teardown, and with fallback reasons recorded on both client and server sides. Error-path tests should use small skb buffers or large dumps to confirm multipart resume behavior and no malformed attributes.
