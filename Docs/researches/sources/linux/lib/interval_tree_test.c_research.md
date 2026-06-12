# Research: sources/linux/lib/interval_tree_test.c

## Purpose

This file is a loadable test module for the interval tree implementation. It measures insert/remove and search cycle counts, verifies overlap iteration against a bitmap oracle, and optionally validates span iteration against Maple Tree range walks.

## Important APIs/Data Structures

- Module parameters control workload size and reproducibility: `nnodes`, `perf_loops`, `nsearches`, `search_loops`, `search_all`, `max_endpoint`, and `seed`.
- Global test state includes `root`, `nodes`, `queries`, and `rnd`.
- `search()` counts interval-tree query results for a range.
- Test phases are `basic_check()`, `search_check()`, `intersection_range_check()`, and `span_iteration_check()` when `CONFIG_INTERVAL_TREE_SPAN_ITER` is enabled.
- `mas_cur_span()` converts the Maple Tree iterator position into a comparable span result for span-iterator validation.

## Control Flow

Module initialization allocates node and query arrays, seeds the pseudo-random state, runs all checks, frees the arrays, and returns `-EAGAIN` so the module unloads immediately after running. `init()` fills random intervals and query points. `basic_check()` repeatedly inserts and removes all nodes and prints average cycles. `search_check()` inserts all nodes, performs repeated queries, counts results, prints cycles and result count, then removes nodes. `intersection_range_check()` rebuilds the tree per loop, creates a bitmap of expected intersections by linear scan, creates another bitmap from interval-tree iteration, and warns if they differ. Optional span iteration stores intervals in both interval tree and Maple Tree, walks spans over random ranges, and warns on mismatches in hole/used state or boundaries.

## Dependencies

- Depends on module infrastructure, module parameters, interval tree API, pseudo-random state, slab allocation, cycle counter, bitmap helpers, and Maple Tree APIs.
- Optional span validation depends on `CONFIG_INTERVAL_TREE_SPAN_ITER`.
- Uses `printk(KERN_ALERT)` for progress and result output.

## Integration Points

- Directly tests `interval_tree_insert()`, `interval_tree_remove()`, `interval_tree_iter_first()`, `interval_tree_iter_next()`, and optional `interval_tree_for_each_span()`.
- Uses Maple Tree as an independent oracle for span coverage.
- Intended integration is manual or automated module insertion in a kernel test configuration.

## Risks

- `init()` computes random starts with modulo `b`; if `max_endpoint` or generated `b` is zero, modulo by zero is possible. The default `max_endpoint = ~0` makes this unlikely but not structurally impossible for all parameter choices.
- Warnings flag failures but the test does not convert all validation mismatches into a nonzero init failure.
- Cycle measurements are approximate and depend on CPU frequency, preemption, and platform counter behavior.
- The module returns `-EAGAIN` deliberately, so harnesses must treat that init failure as expected completion rather than test failure.

## Test/Build Signals

- Build requires module support and the interval tree APIs; span checks compile only with `CONFIG_INTERVAL_TREE_SPAN_ITER`.
- Runtime success signals are printed cycle summaries and absence of `WARN_ON_ONCE` reports.
- Expected final behavior is immediate unload through the `-EAGAIN` return from `interval_tree_test_init()`.
