# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_tqp_stats.c

## Purpose
`hclge_comm_tqp_stats.c` implements shared per-TQP queue-pair statistic helpers. It updates cached RX/TX packet counters from firmware commands, formats ethtool stat names, returns stat counts, copies cached values into ethtool buffers, and resets cached TQP statistics.

## Important APIs/data structures
- `hclge_comm_tqps_update_stats()` loops over all TQPs in `handle->kinfo`, sends RX and TX stats query commands, and accumulates 32-bit firmware deltas into 64-bit cached counters.
- `hclge_comm_tqps_get_stats()` writes cached TX counters followed by cached RX counters into an ethtool stats buffer and returns the advanced pointer.
- `hclge_comm_tqps_get_sset_count()` returns `num_tqps * HCLGE_COMM_QUEUE_PAIR_SIZE`.
- `hclge_comm_tqps_get_strings()` emits ethtool names `txq%u_pktnum_rcd` and `rxq%u_pktnum_rcd` using each TQP global index.
- `hclge_comm_reset_tqp_stats()` zeroes each cached `struct hclge_comm_tqp_stats`.

## Control flow
Stat update starts with the `hnae3_handle` KNIC private queue list. For each queue pointer, the code recovers the containing `struct hclge_comm_tqp`, builds a read descriptor for `HCLGE_OPC_QUERY_RX_STATS`, writes the TQP global index into `desc.data[0]`, sends the command, and adds `desc.data[1]` to the RX counter. It repeats the same flow for `HCLGE_OPC_QUERY_TX_STATS` and the TX counter. Any command failure logs the queue direction/index and aborts with the firmware error.

Readback and string generation do not touch firmware; they iterate the same TQP list and use cached values. Reset simply zeroes cached stats for each TQP.

## Dependencies
The file depends on `hnae3.h` for handle and queue metadata, `hclge_comm_cmd.h` for descriptor setup/send and TQP opcodes, and `hclge_comm_tqp_stats.h` for TQP/stat structures. It also uses kernel `container_of`, endian helpers, `ethtool_sprintf`, and device logging.

## Integration points
- AE ethtool stats callbacks can call update, count, string, and copy helpers to include per-queue packet counts.
- Queue objects in `handle->kinfo.tqp[]` must be embedded in `struct hclge_comm_tqp` so `container_of()` is valid.
- The common command queue must be initialized before update calls because each stat query uses `hclge_comm_cmd_send()`.

## Risks
- Firmware returns 32-bit values that are accumulated into 64-bit counters. If update cadence is too slow for high packet rates, firmware-side wrap handling depends on the command returning deltas or monotonically useful values.
- A single failed RX or TX stats command aborts the whole update; callers should tolerate stale cached counters.
- `container_of()` assumes all `kinfo->tqp[]` entries use the common TQP embedding layout.
- The exported ethtool order is TX counters for all TQPs followed by RX counters; string and value order must remain aligned.

## Test/build signals
- Build signals include successful compilation of the common stats object and callers using exported symbols.
- Runtime signals include visible queue stats in ethtool output, matching string/value counts, and absence of "failed to get tqp stat" logs.
- Useful tests include changing queue counts, resetting stats, and verifying that ethtool names remain aligned with the returned values.
