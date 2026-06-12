# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_ethtool.c

## Purpose
- This file implements the TSNEP driver's ethtool operations.
- It exposes driver identity, MMIO register dumps, debug message level, global and per-queue statistics, optional self-tests, RX flow classification management, channel reporting, timestamp capability reporting, and interrupt coalescing controls.

## Important APIs/Data Structures
- Statistic name arrays are `tsnep_stats_strings`, `tsnep_rx_queue_stats_strings`, and `tsnep_tx_queue_stats_strings`.
- Ettool data layouts are `struct tsnep_stats`, `struct tsnep_rx_queue_stats`, and `struct tsnep_tx_queue_stats`; counts are derived by dividing each structure by `sizeof(u64)`.
- Important helpers include `tsnep_ethtool_get_drvinfo()`, `tsnep_ethtool_get_regs_len()`, `tsnep_ethtool_get_regs()`, `tsnep_ethtool_get_strings()`, `tsnep_ethtool_get_ethtool_stats()`, `tsnep_ethtool_get_sset_count()`, RXNFC get/set handlers, queue lookup helpers, timestamp info, and coalescing get/set handlers.
- `tsnep_ethtool_ops` is the exported ethtool operation table installed by the main driver.

## Control Flow
- Driver info copies `TSNEP` into the driver string and the platform device name into bus info.
- Register dump length starts at `TSNEP_MAC_SIZE` and adds `TSNEP_QUEUE_SIZE` for each queue pair beyond the first; register dump copies that MMIO span from `adapter->addr`.
- String generation emits global stats first, then formatted RX queue strings for each RX queue, then formatted TX queue strings for each TX queue. Test strings are delegated to the optional self-test helper.
- Stats collection aggregates software RX/TX counters from adapter rings, reads MAC and per-RX-queue hardware statistic registers, writes the global stats block, then writes per-RX and per-TX blocks in the same order as the strings.
- RXNFC handling dispatches ethtool classifier count, single rule, all rules, insert, and delete operations to RXNFC helpers.
- Timestamp info advertises software TX timestamping, hardware TX/RX timestamping, raw hardware timestamping, optional PHC index, and supported TX/RX hardware timestamp modes.
- Coalescing helpers locate logical queues that contain RX or TX rings, expose first queue values globally, and program either all queues or one queue through `tsnep_set_irq_coalesce()`.
- The final `tsnep_ethtool_ops` table also delegates link operations to PHYLIB helpers.

## Dependencies
- Includes `tsnep.h`, which provides adapter/ring structures, hardware register constants through `tsnep_hw.h`, self-test stubs, RXNFC helpers, PTP state, and coalescing helpers.
- Uses Linux ethtool, PHYLIB, PTP clock, timestamping, MMIO read/copy, and netdev private-data APIs.
- Reads hardware counters using `ECM_STAT`, `TSNEP_QUEUE(i)`, and `TSNEP_RX_STATISTIC` masks/shifts from `tsnep_hw.h`.

## Integration Points
- Exported `tsnep_ethtool_ops` is assigned to the netdev by the TSNEP main driver.
- Consumes software counters maintained by TX/RX datapath code in `struct tsnep_tx` and `struct tsnep_rx`.
- Calls RXNFC helpers for classifier state, self-test helpers when configured, PHYLIB helpers for link settings, and PTP clock APIs for PHC reporting.
- Uses queue coalescing helpers implemented outside this file to read and program interrupt delay registers.

## Risks
- Stats strings and stats data must stay in exact order and count alignment; adding a field without updating the matching string array corrupts ethtool output.
- Counts are derived from packed `u64` structs; adding non-`u64` fields or padding-sensitive changes would break the count model.
- Register dumps copy raw MMIO for a length based on queue counts; incorrect queue count initialization can expose invalid register space.
- Global coalescing get reports only the first RX and first TX queue values, so heterogeneous per-queue coalescing is only visible through per-queue APIs.
- `get_sset_count()` returns the optional self-test helper result directly; disabled self-tests report `-EOPNOTSUPP`, which callers must handle.

## Test/Build Signals
- Build signals include successful export/link of `tsnep_ethtool_ops` and availability of all delegated helpers from TSNEP sibling objects.
- Ettool runtime signals include `ethtool -i`, `ethtool -d`, `ethtool -S`, RX classifier get/set/list commands, `ethtool -l`, timestamp capability output, and global/per-queue coalescing get/set commands working without warnings.
- Counter validation signals include global stats equaling the sum of per-queue software counters plus hardware error counters read from the documented registers.
