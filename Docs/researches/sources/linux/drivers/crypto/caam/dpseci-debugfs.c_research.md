# Research: sources/linux/drivers/crypto/caam/dpseci-debugfs.c

## Purpose
This file provides a small debugfs interface for DPAA2/DPSECI-backed CAAM instances, focused on frame queue occupancy statistics for RX and TX virtual FQIDs.

## Important APIs/Data Structures
- `dpseci_dbg_fqs_show()`: `seq_file` callback that queries pending frame/byte counts for each RX and TX queue pair.
- `dpaa2_dpseci_debugfs_init()` / `dpaa2_dpseci_debugfs_exit()`: create and remove the per-device debugfs directory and `fq_stats` file.
- Relies on `struct dpaa2_caam_priv` fields such as `num_pairs`, `rx_queue_attr`, `tx_queue_attr`, `dev`, and `dfs_root`.

## Control Flow
When enabled, initialization creates a top-level debugfs directory named after the device and installs a read-only `fq_stats` file backed by `DEFINE_SHOW_ATTRIBUTE`. Reads iterate across all queue pairs, use `dpaa2_io_query_fq_count()` to fetch hardware counters, and print RX then TX tables. Exit simply removes the debugfs subtree recursively.

## Dependencies
- Kernel `debugfs`, `seq_file`, and device APIs.
- DPAA2 CAAM private definitions from `caamalg_qi2.h`.
- DPAA2 I/O service `dpaa2_io_query_fq_count()`.

## Integration Points
- Intended for the DPAA2 CAAM algorithm/backend stack rather than the classic JR/QI path.
- Complements, rather than replaces, the controller-level debugfs infrastructure in `debugfs.c`.

## Risks
- Queue count queries that fail are silently skipped, which can hide partial visibility issues.
- The output is informational only and not a stable ABI.

## Test/Build Signals
- Compiled only with `CONFIG_DEBUG_FS`.
- Runtime validation is simply successful creation of `fq_stats` and plausible queue statistics output.
