# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_stats.c

## Purpose

`bnx2x_stats.c` implements the bnx2x statistics subsystem. It initializes hardware, firmware, queue, port, function, and netdev statistics; posts periodic statistics ramrods and DMAE transfers; updates software counters from MAC/NIG/storm data; preserves counters across resets/unload; and provides a small statistics state machine. It also integrates SR-IOV by asking the IOV layer to add VF queue stats requests before sending firmware stats ramrods.

## Important APIs/Data Structures

- Public entry points are `bnx2x_memset_stats()`, `bnx2x_stats_init()`, `bnx2x_stats_handle()`, `bnx2x_save_statistics()`, `bnx2x_afex_collect_stats()`, and `bnx2x_stats_safe_exec()`.
- `bnx2x_stats_stm` maps `STATS_STATE_DISABLED`/`STATS_STATE_ENABLED` and events (`STATS_EVENT_PMF`, `LINK_UP`, `UPDATE`, `STOP`) to actions.
- `bp->fw_stats_req` and `bp->fw_stats_data` are the firmware statistics ramrod request/response areas. `bnx2x_prep_fw_stats_req()` prepares static port/PF/FCoE/queue queries.
- `bp->stats_dmae`, `bnx2x_sp(bp, dmae[])`, `bnx2x_sp(bp, stats_comp)`, `port_stats`, `func_stats`, `mac_stats`, and `nig_stats` are used for hardware/MCP DMAE statistics flow.
- `bp->eth_stats`, `bp->func_stats`, `bp->dev->stats`, `bp->fp_stats[]`, and corresponding `_old` snapshots hold accumulated software-visible counters.
- Arithmetic macros from `bnx2x_stats.h` (`ADD_64`, `DIFF_64`, `UPDATE_QSTAT`, `UPDATE_EXTEND_*`, `UPDATE_FSTAT_QSTAT`, etc.) provide rollover-aware counter updates.

## Control Flow

Initialization starts in `bnx2x_stats_init()`. VFs only clear local statistics through `bnx2x_memset_stats()`. PFs initialize pending/completion counters, read MCP port/function statistics addresses, optionally handle PMF migration, snapshot NIG base counters, prepare firmware stats requests, clear stale SP statistics, and reset software statistics.

`bnx2x_prep_fw_stats_req()` constructs a reusable firmware stats request. It writes the storm counters DMA address, initializes storm counters to invalid values, adds port and PF queries, optionally adds FCoE, and adds one query per Ethernet queue. `bnx2x_storm_stats_post()` increments the driver stats counter, calls `bnx2x_iov_adjust_stats_req()` to append enabled VF queue stats, dumps the request for debug, posts `RAMROD_CMD_ID_COMMON_STAT_QUERY`, and marks stats pending on success.

Hardware stats are moved with DMAE. `bnx2x_port_stats_init()` prepares writes to MCP port/function stats and reads MAC/NIG register blocks according to active MAC type. `bnx2x_hw_stats_post()` either writes a prepared DMAE command to the loader or issues a DMAE with completion. `bnx2x_stats_comp()` waits for DMAE completion. PMF and stop flows use variants that copy stats to/from MCP shared-memory locations.

Periodic updates enter through `bnx2x_stats_handle(..., STATS_EVENT_UPDATE)`. The state machine calls `bnx2x_stats_update()` in enabled state. PF updates wait for DMAE completion, update hardware MAC/NIG stats if PMF, validate storm counters, update storm/queue stats, update netdev and driver counters, and post the next hardware and storm requests. VFs skip hardware collection and update only storm/software counters.

Storm update logic validates X/U/C/T storm counters against the last posted request counter, then iterates Ethernet queues. It converts tstorm/ustorm/xstorm per-queue stats into per-queue totals, updates TPA counters, aggregates queue deltas into function and Ethernet stats, accounts error bytes and firmware discard counters, clears `stats_pending`, and advances host function stats markers.

Stop and save paths preserve counters. `bnx2x_stats_stop()` drains completions, performs a final update, copies PMF port stats back if needed, posts and waits for final hardware stats. `bnx2x_save_statistics()` snapshots queue and netdev counters so a later reset/unload path can continue cumulative values.

## Dependencies

The file includes `bnx2x_stats.h`, `bnx2x_cmn.h`, and `bnx2x_sriov.h`. It relies on bnx2x slowpath DMA memory helpers, DMAE command helpers, firmware stats structures, MAC/NIG register definitions, MCP shared memory accessors, queue iteration macros, netdev statistics, PMF/link state fields, FCoE conditional state, and SR-IOV stats-query adjustment.

## Integration Points

- The driver timer and link/PMF events call `bnx2x_stats_handle()`.
- SR-IOV integration occurs in `bnx2x_storm_stats_post()` through `bnx2x_iov_adjust_stats_req()` and in `bnx2x_stats_safe_exec()` used by VF close to avoid DMA into freed VF stats buffers.
- Core load/reset/unload paths call `bnx2x_stats_init()`, `bnx2x_memset_stats()`, and `bnx2x_save_statistics()`.
- AFEX/VIC collection uses `bnx2x_afex_collect_stats()` to aggregate Ethernet and optional FCoE stats into an external `afex_stats` buffer.
- Linux netdev statistics are updated through `bp->dev->stats` in `bnx2x_net_stats_update()`.

## Risks

- Stats ramrods require strict ordering using `bp->stats_counter`; out-of-order or missing storm completions trigger retries and eventually `bnx2x_panic()` after repeated misses.
- DMAE lengths and offsets vary by chip, MAC type, MCP support, and shared-memory version; incorrect length calculations can overflow buffers or omit counters.
- Counter math must handle wraparound and high/low carry consistently. The macro-heavy implementation is compact but easy to misuse.
- VF close depends on `bnx2x_stats_safe_exec()` to prevent firmware from DMAing into a VF stats buffer after the VF releases it.
- `bnx2x_iov_adjust_stats_req()` modifies the command count dynamically, so PF and VF stats query sizing must remain consistent with allocated firmware request space.

## Test/Build Signals

- Build coverage should include PF, VF, FCoE enabled/disabled, SR-IOV enabled/disabled, and supported MAC type branches.
- Runtime signals include regular stats ramrod completions with matching storm counters, `stats_pending` returning to zero, netdev counters increasing under traffic, no DMAE timeout from `bnx2x_stats_comp()`, and preserved counters across reset/unload.
- Hardware tests should exercise BMAC, EMAC, UMAC/XMAC, PMF migration, MCP absent/present modes, SR-IOV VF stats collection, and VF close while stats are pending.
