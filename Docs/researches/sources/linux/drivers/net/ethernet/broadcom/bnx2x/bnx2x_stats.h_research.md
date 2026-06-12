# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_stats.h

## Purpose

`bnx2x_stats.h` defines the software statistics data model and counter arithmetic helpers for bnx2x. It declares Ethernet, queue, preserved-old, netdev-old, firmware-old, and NIG statistics structures; declares the stats event/state enums; provides rollover-aware high/low counter macros; and exposes the public stats subsystem APIs implemented in `bnx2x_stats.c`.

## Important APIs/Data Structures

- `struct nig_stats` mirrors NIG counters that are read through registers/DMAE.
- `enum bnx2x_stats_event` and `enum bnx2x_stats_state` drive the statistics state machine.
- `struct bnx2x_eth_stats` holds driver-visible aggregate Ethernet counters, including bytes/packets, MAC errors, pause/PFC, BRB drops, driver drops, TPA, recovery, EEE, and PTP-related counters.
- `struct bnx2x_eth_q_stats` holds per-queue Ethernet counters and queue-local driver/FW discard counters.
- `struct bnx2x_eth_stats_old`, `struct bnx2x_eth_q_stats_old`, `struct bnx2x_net_stats_old`, and `struct bnx2x_fw_port_stats_old` preserve selected counters across resets/unload or track previous values for delta accounting.
- Public functions are `bnx2x_memset_stats()`, `bnx2x_stats_init()`, `bnx2x_stats_handle()`, `bnx2x_stats_safe_exec()`, `bnx2x_save_statistics()`, and `bnx2x_afex_collect_stats()`.
- Macros such as `ADD_64`, `DIFF_64`, `SUB_64`, `ADD_64_LE`, `UPDATE_STAT64`, `UPDATE_EXTEND_TSTAT`, `UPDATE_QSTAT`, `UPDATE_FSTAT_QSTAT`, and `UPDATE_FW_STAT` implement carry/borrow-aware 64-bit statistics from split 32-bit or little-endian hardware fields.

## Control Flow

The header does not run control flow directly. Its enums select the actions in `bnx2x_stats.c`'s state table, and its update macros are expanded inside the stats update functions. The typical flow is: initialize stats structures, post firmware/hardware stats requests, periodically update old/new deltas using these macros, copy aggregate values to netdev stats, and save selected old values before unload/reset.

## Dependencies

The header includes `<linux/types.h>` and forward-declares `struct bnx2x`. The structures and macros assume Linux integer types, little-endian conversion helpers, `UINT_MAX`, and firmware/hardware counter naming conventions used by `bnx2x_stats.c`. The `struct_group` use in `bnx2x_eth_stats` lets the implementation copy shared MAC statistics as a contiguous group.

## Integration Points

- `bnx2x_stats.c` is the direct implementation consumer of nearly all structures and macros.
- The core bnx2x device structure embeds these stats structures and passes them to netdev, firmware, management, and AFEX reporting paths.
- Queue fastpath stats use `struct bnx2x_eth_q_stats` and `struct bnx2x_eth_q_stats_old` to aggregate per-queue values into function-level stats.
- External code calls the declared public functions to initialize, drive, safely synchronize with, save, and collect statistics.

## Risks

- Macro arguments are evaluated as lvalues and often encode field-name fragments; incorrect use can silently update the wrong fields.
- Carry/borrow behavior is central to correctness because many hardware counters are split high/low values or deltas from previous snapshots.
- Structure layout matters for `BUILD_BUG_ON()`/`memcpy()` behavior in the implementation, especially the `shared` group in `struct bnx2x_eth_stats`.
- The old-stat structures contain only selected fields; missing a field that must persist across reset causes visible counter regression.

## Test/Build Signals

- Successful kernel builds validate field names used by macro expansions in `bnx2x_stats.c`.
- Counter correctness should be validated with traffic that crosses 32-bit boundaries, reset/unload cycles, queue-level and aggregate comparisons, and management/AFEX collection.
- Build configurations should include compilers that support `struct_group` and both 32-bit and 64-bit `long` behavior because `bnx2x_hilo()` in the implementation changes behavior with `BITS_PER_LONG`.
