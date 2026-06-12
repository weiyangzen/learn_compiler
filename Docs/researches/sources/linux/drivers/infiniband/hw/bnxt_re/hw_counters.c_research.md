# Research: sources/linux/drivers/infiniband/hw/bnxt_re/hw_counters.c

## Purpose
`hw_counters.c` translates BNXT hardware and firmware RoCE statistics into RDMA core hardware counters and InfiniBand PMA MAD counter responses.

## Important APIs/Data Structures
- `bnxt_re_stat_descs[]` names each `enum bnxt_re_hw_stats` counter.
- `bnxt_re_ib_alloc_hw_port_stats()` allocates RDMA hardware stats with either standard or extended counter count.
- `bnxt_re_ib_get_hw_stats()` fills `struct rdma_hw_stats` from context DMA stats, RoCE error stats, and optional extended stats.
- `bnxt_re_assign_pma_port_counters()` and `bnxt_re_assign_pma_port_ext_counters()` write PMA MAD counter payloads.
- `struct bnxt_re_stats` contains cached RoCE error and extended-stat structures plus resource/pacing counters.

## Control Flow
RDMA stats allocation selects `BNXT_RE_NUM_EXT_COUNTERS` on P5/P7 chips and `BNXT_RE_NUM_STD_COUNTERS` otherwise. Stats reads validate `port` and `stats`, copy basic packet/error/discard values from `rdev->qplib_ctx.stats.dma`, and, when `BNXT_RE_FLAG_ISSUE_ROCE_STATS` is set, query firmware RoCE error stats. If the firmware query fails, the flag is cleared and the call returns the counter count. If extended stats are supported for the chip/function, it queries extended stats by PCI function ID and copies per-op RoCE counters, CNP/ECN counters, out-of-buffer, and out-of-sequence values. PMA helpers similarly choose between context DMA stats and extended RoCE-only stats based on chip generation and VF state, then encode values in big-endian PMA formats.

## Dependencies
The file depends on RDMA MAD/PMA structures, PCI function extraction, local qplib SP/RCFW/resource headers, `bnxt_re.h`, and `hw_counters.h`. Firmware/qplib functions provide RoCE error and extended-stat retrieval.

## Integration Points
`ib_verbs.c` calls the PMA assignment helpers from `bnxt_re_process_mad()`. RDMA device operation tables can use the allocation and get-stats functions for sysfs/RDMA-core hardware counter exposure. Debugfs `info` separately exposes resource watermarks stored in `rdev->stats`.

## Risks
- `bnxt_re_ib_get_hw_stats()` returns the number of counters even on some query failures, relying on clearing `BNXT_RE_FLAG_ISSUE_ROCE_STATS` to suppress future failed queries.
- PMA 32-bit counters truncate lower hardware values as required by legacy PMA fields.
- The choice between context DMA stats and RoCE-only extended stats is chip/VF-specific; incorrect feature detection changes user-visible accounting.
- Derived counters such as request CQE error and response remote access errors are sums of firmware fields and can double-count relative to raw fields if interpreted incorrectly.

## Test/Build Signals
Build coverage checks descriptor array indices against the enum. Runtime signals include successful RDMA hw stats allocation, `rdma statistic` reads returning named counters, PMA MAD queries for `IB_PMA_PORT_COUNTERS` and `IB_PMA_PORT_COUNTERS_EXT`, and correct behavior when firmware extended-stat queries fail or are unsupported.
