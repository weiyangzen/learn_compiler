# Research: sources/linux/net/smc/smc_stats.h

## Purpose

`smc_stats.h` defines the in-kernel SMC statistics schema and the macros used by fast paths to update per-CPU counters with minimal overhead.

## Important APIs and Data Structures

- `SMC_MAX_FBACK_RSN_CNT` fixes the number of tracked fallback reasons per client and server side.
- `enum SMC_BUF_*` defines histogram buckets from 8 KiB through greater-than-1024 KiB.
- `struct smc_stats_rsn`, `struct smc_stats_rmbcnt`, `struct smc_stats_memsize`, `struct smc_stats_tech`, and `struct smc_stats` form the per-netns statistics payload.
- Macros such as `SMC_STAT_TX_PAYLOAD`, `SMC_STAT_RX_PAYLOAD`, `SMC_STAT_RMB_SIZE`, `SMC_STAT_RMB_TX_FULL`, `SMC_STAT_RMB_RX_FULL`, and `SMC_STAT_INC` update per-CPU fields.
- `SMC_STAT_CLNT_SUCC_INC()` and `SMC_STAT_SERV_SUCC_INC()` classify successful handshakes by SMC-D/SMC-R and v1/v2.

## Control Flow

The macros choose SMC-D when `conn.lnk` is absent and SMC-R otherwise. Payload macros increment operation counts unconditionally, then, for successful positive lengths, bucket the requested length and add returned bytes. RMB size macros either add a buffer to usage and histogram buckets or subtract it on release. Handshake macros inspect CLC accept or init structures to increment versioned success counters.

## Dependencies

The header depends on per-CPU counter primitives, `linux/smc.h` UAPI constants for technology IDs, `smc_clc.h` for handshake message/init structures, and `sock_net()` access to namespace-local SMC stats.

## Integration Points

TX, RX, buffer allocation, and handshake paths include this header to record runtime behavior. `smc_stats.c` exports the same structures over SMC generic netlink.

## Risks

Because these are macros, arguments must be safe for single evaluation expectations in each local binding and must point to live sockets and initialized `net->smc.smc_stats`. Bucket calculations assume positive byte lengths and 8 KiB bucket granularity. The stats layout is also coupled to `smc_stats.c` aggregation, which sums the struct as a `u64` array.

## Test and Build Signals

Build signals include all SMC users compiling without type mismatches from macro expansion. Runtime signals include correct per-tech counts for SMC-D and SMC-R traffic, byte totals matching send/receive return values, RMB usage returning to zero after teardown, and netlink output matching the field schema.
