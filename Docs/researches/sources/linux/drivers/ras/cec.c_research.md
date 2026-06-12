# Research: sources/linux/drivers/ras/cec.c

## Purpose
`cec.c` implements the RAS Correctable Errors Collector. It tracks correctable DRAM errors by page frame number, decays old entries, and soft-offlines pages whose correctable-error count reaches a configurable threshold.

## Important APIs/Data Structures
- Core state: static `struct ce_array ce_arr`, containing a page-sized sorted `u64` array, counters, flags, and statistics.
- Encoded element layout: upper bits hold PFN, then decay bits, then count bits. Macros `PFN()`, `DECAY()`, `COUNT()`, and `FULL_COUNT()` decode entries.
- Main insertion path: `cec_add_elem(u64 pfn)`.
- Debugfs knobs: `decay_interval`, `action_threshold`, and optional debug-only `pfn`/`array`.
- Notifier: `cec_nb` registers with the MCE decode chain at `MCE_PRIO_CEC`.

## Control Flow
`cec_init()` allocates one zeroed page for the array, creates debugfs nodes under the RAS root, starts delayed decay work, and registers the MCE notifier. Intel systems default `action_threshold` to 2, while other systems default to the maximum count.

When a correctable memory MCE with a usable address arrives, `cec_notifier()` inserts `m->addr >> PAGE_SHIFT`. `cec_add_elem()` locks the array, evicts the lowest full-count element if full, binary-searches for the PFN, inserts or updates it, refreshes its decay generation, increments the count, and queues soft offlining via `memory_failure_queue()` if the threshold is reached. Periodic work and insertion pressure call `do_spring_cleaning()` to decrement decay state.

## Dependencies
The collector depends on x86 MCE helpers, memory failure/offline APIs, workqueues, debugfs, the RAS debugfs root, and kernel page-size assumptions for encoding count/decay bits.

## Integration Points
`ras.c` invokes `parse_cec_param()` from the `ras=` kernel parameter path. `debugfs.c` provides the root directory. The MCE decode chain uses `MCE_HANDLED_CEC` to mark events consumed by the collector when no threshold action was taken.

## Risks
The data structure is intentionally simple and bounded to one page; insertion and deletion use `memmove()` and O(n) LRU eviction. `del_lru_elem_unlocked()` returns `PFN(ca->array[min_idx])` after deleting, so callers should treat the return only as a warning signal, not authoritative state. Debugfs threshold writes store the user value before clamping `action_threshold`, so the backing variable can display a value above the effective threshold.

## Test/Build Signals
Build requires `CONFIG_RAS_CEC` and MCE support. Runtime signals include `Correctable Errors collector initialized`, debugfs files under `ras/cec`, soft-offline log messages, and correct parsing of `ras=cec_disable`.
