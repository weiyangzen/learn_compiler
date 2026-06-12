# Research: sources/linux/mm/page_counter.c

## Purpose

`page_counter.c` implements hierarchical page accounting and limiting. It provides lockless counters for page usage, maximum limits, watermarks, failure counts, and memory protection values used by cgroup-style memory controllers. Counters form parent/child trees, so charges and uncharges propagate from a leaf counter up to all ancestors.

The file is intentionally small and atomic-heavy: the normal charge path must be cheap, concurrent, and safe while still allowing limit changes and memory protection calculations.

## Important APIs/Data Structures

The central data structure is `struct page_counter`, accessed through fields such as `usage`, `max`, `parent`, `watermark`, `local_watermark`, `failcnt`, `track_failcnt`, `protection_support`, `min`, `low`, `min_usage`, `low_usage`, `children_min_usage`, `children_low_usage`, `emin`, and `elow`.

Primary APIs are `page_counter_charge()`, `page_counter_try_charge()`, `page_counter_uncharge()`, `page_counter_cancel()`, `page_counter_set_max()`, `page_counter_set_min()`, `page_counter_set_low()`, `page_counter_memparse()`, and, under memory-controller configurations, `page_counter_calculate_protection()`.

Internal helpers include `track_protection()`, `propagate_protected_usage()`, and `effective_protection()`. These maintain used portions of `memory.min` and `memory.low` style protections and derive effective recursive protection values.

## Control Flow

Unconditional charging uses `page_counter_charge()`. It walks from the target counter to the root, atomically adds the page count to each `usage`, optionally propagates protected usage, and updates `local_watermark` and `watermark` when the new usage exceeds previous peaks.

Limit-checked charging uses `page_counter_try_charge()`. It speculatively increments each counter first, then checks whether the new usage exceeds `max`. If a limit is exceeded, it subtracts the speculative charge from the failing counter, optionally increments `failcnt`, records the failing counter through `fail`, and cancels charges already applied to lower ancestors.

Uncharging uses `page_counter_uncharge()`, which walks the same parent chain and calls `page_counter_cancel()` on each counter. `page_counter_cancel()` subtracts from `usage`, warns and clamps to zero on underflow, and updates protected usage when enabled.

`page_counter_set_max()` updates the maximum limit with a read-swap-read protocol. It refuses a new limit below current usage, swaps in the new limit, and retries if a racing charge could have observed the old limit while increasing usage beyond the new one.

`page_counter_set_min()` and `page_counter_set_low()` store new protection settings and recalculate protected usage from the changed counter up to the root. `page_counter_memparse()` converts user text to page counts, accepting a configured string such as `max` or `-1` as `PAGE_COUNTER_MAX`.

When enabled for memory controllers, `page_counter_calculate_protection()` is used during top-down tree traversal. It skips the root and unused counters, directly applies declared protection at the first level below root, and otherwise computes effective min/low values from parent effective protection, sibling protected usage, actual usage, and recursive protection mode.

## Dependencies

This file depends on `linux/page_counter.h` for `struct page_counter` and inline accessors, atomic operations from `linux/atomic.h`, parsing helpers from kernel headers, scheduler rescheduling through `cond_resched()`, and page-size definitions from `asm/page.h`.

Protection calculation is compiled only when `CONFIG_MEMCG` or `CONFIG_CGROUP_DMEM` is enabled. The rest of the file is generic page-counter infrastructure and does not directly depend on a specific controller implementation.

## Integration Points

Memory controller code uses these counters for memory, swap, kmem, tcp memory, device memory, and hugetlb-style hierarchical accounting. The API surface supports both strict charge attempts that can fail at a limit and unconditional accounting for paths that already validated limits elsewhere.

The protection APIs integrate with reclaim policy by maintaining `min`/`low` usage summaries and effective thresholds (`emin`/`elow`) that reclaim can consult when deciding how aggressively to reclaim from a subtree.

Watermarks and fail counts are reporting integration points. They are deliberately racy but stable enough for statistics, peak reporting, and resettable local peak views.

## Risks

The speculative charge algorithm trades exact fairness for speed. A large racing charge can transiently block a smaller charge, so callers must tolerate conservative failures and reclaim attempts.

`page_counter_set_max()` relies on memory ordering between atomic add and limit reads. Changes to this protocol could permit a limit to be lowered below a racing charge without retry.

Watermarks and failure counts are intentionally racy. They are suitable for statistics but must not be used as exact synchronization or correctness conditions.

Protection propagation depends on parent/child aggregate fields and non-atomic snapshots of usage and settings. Incorrect traversal order or isolated calls to `page_counter_calculate_protection()` can produce stale or misleading effective protection, which is why the function warns that it is only valid during top-down tree iteration.

Underflow in `page_counter_cancel()` indicates an accounting bug. The code clamps to zero after warning to keep the system moving, but the original imbalance still needs investigation.

## Test/Build Signals

Compile coverage should include builds with and without `CONFIG_MEMCG` or `CONFIG_CGROUP_DMEM`, because effective protection code is conditional. Runtime validation should cover hierarchical charge/uncharge, failed charge rollback, max-limit lowering under racing charges, watermark updates, fail count behavior, min/low protection propagation, and underflow warnings.

Useful signals are `WARN_ONCE` underflow reports, unexpected `-EBUSY` from `page_counter_set_max()`, inaccurate or non-monotonic peak readings, and reclaim behavior that does not match configured `min`/`low` protection.
