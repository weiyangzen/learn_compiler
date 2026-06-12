# Research: sources/linux/mm/page-writeback.c

## Purpose

`sources/linux/mm/page-writeback.c` manages dirty page accounting, dirty throttling, background writeback thresholds, writeback bandwidth estimation, per-backing-device dirty shares, sysctl controls, and folio dirty/writeback state transitions. It is the central policy layer between tasks that dirty page cache and flusher or filesystem writeback operations.

## Important APIs and Data Structures

- Sysctl state: `dirty_background_ratio`, `dirty_background_bytes`, `vm_dirty_ratio`, `vm_dirty_bytes`, `dirty_writeback_interval`, `dirty_expire_interval`, and `vm_highmem_is_dirtyable`.
- `struct wb_domain global_wb_domain`: global dirty/writeback domain with completion fractions, dirty limit, lock, and period timer.
- `struct dirty_throttle_control`: stack context used to calculate dirty availability, thresholds, wb shares, and position ratios for global and memcg domains.
- BDI ratio APIs: `bdi_set_min_ratio()`, `bdi_set_max_ratio()`, byte variants, and `bdi_set_strict_limit()`.
- Dirty limit APIs: `global_dirty_limits()`, `node_dirty_ok()`, `wb_calc_thresh()`, `cgwb_calc_thresh()`, `wb_over_bg_thresh()`.
- Throttling APIs: `balance_dirty_pages_ratelimited_flags()` and `balance_dirty_pages_ratelimited()`.
- Writeback iteration APIs: `tag_pages_for_writeback()`, `writeback_iter()`, `do_writepages()`.
- Folio state APIs: `filemap_dirty_folio()`, `folio_mark_dirty()`, `folio_clear_dirty_for_io()`, `__folio_start_writeback()`, `__folio_end_writeback()`, and writeback wait helpers.

## Control Flow

Dirty limit calculation starts with `global_dirtyable_memory()` or `node_dirtyable_memory()`, subtracting reserves and adding clean file LRU pages. `domain_dirty_limits()` turns global sysctl ratios or byte limits into `bg_thresh` and `thresh`, scaling byte settings into ratios for memcg domains. Per-wb thresholds come from `__wb_calc_thresh()`, which uses proportional writeout completions and BDI min/max ratios to assign each backing device a dirty share.

When a task dirties file-backed memory, `folio_mark_dirty()` delegates to the mapping's `dirty_folio` operation, commonly `filemap_dirty_folio()`. That function sets the folio dirty bit, accounts dirty pages through `folio_account_dirtied()`, marks the xarray dirty tag, and marks the inode dirty. The caller periodically enters `balance_dirty_pages_ratelimited_flags()`, which uses per-task and per-CPU counters to decide when to call `balance_dirty_pages()`.

`balance_dirty_pages()` repeatedly calculates global and optional memcg domain state, starts background writeback above background thresholds, detects freerun state, computes wb limits, chooses the stricter domain by lower `pos_ratio`, updates bandwidth and dirty rate limits at `BANDWIDTH_INTERVAL`, and sleeps the task unless `BDP_ASYNC` asks for `-EAGAIN`. Position control combines a cubic global dirty ratio with a per-wb control line and special strict-limit behavior.

Writeback itself uses `writeback_iter()` for filesystem `->writepages` implementations. It initializes a folio batch, optionally tags dirty pages as `PAGECACHE_TAG_TOWRITE`, retrieves and locks folios, waits for existing writeback in sync mode, clears dirty state for I/O, and preserves the first writeback error. `do_writepages()` invokes the mapping operation, retries `-ENOMEM` during sync writeback with reclaim throttling, and refreshes bandwidth estimates.

Folio writeback state transitions are explicit. `folio_clear_dirty_for_io()` serializes against dirty PTEs, deaccounts dirty stats, and leaves xarray tags temporarily inconsistent while the folio is locked. `__folio_start_writeback()` sets `PG_writeback`, xarray writeback tags, wb stats, superblock inode writeback state, and accessibility checks. `__folio_end_writeback()` clears writeback tags, updates completion fractions through `__wb_writeout_add()`, decrements writeback stats, and wakes waiters.

## Dependencies

The file depends on page and folio primitives, address_space xarrays, writeback control structures, backing-dev infrastructure, memcg writeback, proportional fractions (`fprop`), percpu counters, sysctl, CPU hotplug, scheduler sleep and signal state, tracepoints, reclaim throttling, inode dirtying, superblock writeback state, and architecture folio accessibility hooks.

## Integration Points

Filesystem `address_space_operations` call into dirty and writeback helpers and may implement `->writepages` using `writeback_iter()`. The page cache and mmap fault paths use folio dirty helpers. Flusher threads call `wb_over_bg_thresh()` and `do_writepages()`. BDI registration and device policies use the min/max/strict-limit APIs. Memcg writeback supplies per-cgroup domains and stats. Sysctl exposes dirty limits and writeback intervals under `vm`. CPU hotplug recalculates global ratelimits.

## Risks

Dirty throttling is sensitive to accounting drift, integer scaling, and feedback-loop stability. Per-wb threshold computation must avoid starving inactive devices while preventing slow devices from accumulating excessive dirty pages. Strict-limit devices, stacked devices, and memcg domains use different counters and can deadlock or stall if thresholds are wrong. Folio dirty/writeback transitions intentionally permit short-lived xarray tag inconsistency under lock, so lock ordering and caller contracts are critical. `writeback_iter()` callers must keep iterating until it returns `NULL`; manual breaks can leak batch state or lose saved errors. Sysctl byte settings must fit 32-bit page limits.

## Test and Build Signals

Signals include writeback tracepoints, `trace_global_dirty_state`, dirty ratelimit traces, sysctl behavior, flusher wakeups, and dirty/writeback vmstat counters. Tests should cover ratio and byte sysctl changes, highmem dirtyable settings, BDI min/max/strict-limit APIs, memcg writeback, many concurrent dirtiers, async `BDP_ASYNC` callers, slow or stalled backing devices, `WB_SYNC_ALL` writeback error preservation, folio redirty, truncate races, and writeback wait helpers. Build coverage should include `CONFIG_CGROUP_WRITEBACK`, !`CONFIG_CGROUP_WRITEBACK`, `CONFIG_HIGHMEM`, and sysctl-disabled variants.
