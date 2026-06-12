# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-debugfs.c

## Purpose
This file implements DPAA2 Ethernet debugfs diagnostics for per-CPU stats, frame queue stats, channel stats, and buffer pool state.

## Important APIs/Data Structures
- `dpaa2_dbg_root` is the global debugfs root named `dpaa2-eth`.
- `dpaa2_dbg_cpu_show()` prints per-CPU packet/error/SG/enqueue-busy counters.
- `dpaa2_dbg_fqs_show()` prints active FQ IDs, CPU, traffic class, type, software frame count, and pending frame count.
- `dpaa2_dbg_ch_show()` prints channel ID, target CPU, dequeue busy, frame/CDAN counters, average frames per CDAN, and buffer count.
- `dpaa2_dbg_bp_show()` prints BPIDs, queried buffer counts, and which channels use each buffer pool.
- `dpaa2_dbg_add()` creates per-interface files under a `dpni.<id>` directory.

## Control Flow
Module or driver init calls `dpaa2_eth_dbg_init()` to create the root. Per-interface setup calls `dpaa2_dbg_add()`, which creates `cpu_stats`, `fq_stats`, `ch_stats`, and `bp_stats`. Reads invoke seq_file show functions and query live driver state and DPIO buffer/FQ counts. Interface teardown removes the per-interface directory recursively, and module exit removes the root.

## Dependencies
The file depends on debugfs, seq_file show attributes, DPAA2 private structures from `dpaa2-eth.h`, FSL MC device IDs, DPIO FQ/BP query helpers, and per-CPU stats.

## Integration Points
The debugfs helper declarations come from `dpaa2-eth-debugfs.h`. The show functions inspect `dpaa2_eth_priv` fields populated by the main DPAA2 driver: `percpu_stats`, `percpu_extras`, `fq[]`, `channel[]`, `bp[]`, and debugfs directory storage.

## Risks
- `dpaa2_dbg_ch_show()` divides by `ch->stats.cdan`; a zero CDAN count would make the diagnostic read unsafe.
- Debugfs reads inspect live counters and topology without heavy locking, so values are diagnostic snapshots.
- Buffer pool and FQ query failures are partially handled; BP query errors abort the read.

## Test/Build Signals
Build requires `CONFIG_DEBUG_FS`. Runtime signals are readable files under debugfs `dpaa2-eth/dpni.<id>/`, nonzero counters under traffic, and no read failures or divide errors on freshly initialized devices.
