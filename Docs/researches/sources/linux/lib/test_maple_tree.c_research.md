# Research: sources/linux/lib/test_maple_tree.c

## Purpose

`test_maple_tree.c` is a comprehensive self-test and optional benchmark module for the Maple Tree API. It validates single-index storage, range storage, allocation-range search, reverse allocation search, iteration, find/next/previous helpers, node splitting/merging, gap accounting, store-with-GFP behavior, fork/copy behavior, fuzzer-derived cases, empty-area search, state handling, and cyclic allocation.

## Important APIs and Data Structures

- `static DEFINE_MTREE(tree)` is the shared test tree repeatedly initialized and destroyed.
- Wrapper helpers such as `mtree_insert_index()`, `mtree_test_insert()`, `mtree_test_store_range()`, `mtree_test_insert_range()`, `mtree_test_load()`, and `mtree_test_erase()` provide uniform test calls.
- `MT_BUG_ON()` counts run/pass totals when `CONFIG_DEBUG_MAPLE_TREE` is not enabled and logs failures with function/line context.
- Many check helpers focus on one invariant family, including `check_ranges()`, `check_alloc_range()`, `check_alloc_rev_range()`, `check_iteration()`, `check_forking()`, `check_find()`, `check_find_2()`, `check_next_entry()`, `check_prev_entry()`, `check_gap_combining()`, `check_empty_area_window()`, and `alloc_cyclic_testing()`.
- Compile-time benchmark toggles such as `BENCH_SLOT_STORE`, `BENCH_NODE_STORE`, `BENCH_AWALK`, and related defines replace the correctness suite with a specific benchmark path.

## Control Flow

`maple_tree_seed()` is the module init entry. It prints a start banner, optionally runs one benchmark if a benchmark macro is enabled, otherwise executes a long sequence of correctness checks. Most checks initialize `tree` with either no flags or `MT_FLAGS_ALLOC_RANGE`, perform a focused operation sequence, and call `mtree_destroy()` afterward. The late sequence covers explicit insertion/load scenarios, duplicate insertion checks, sequential and reverse sequential tests, split-boundary tests, next/previous/find behavior, gap combining, node overwrite, spanning relatives, fuzzer cases, empty-area behavior, state handling, and cyclic allocation. It then waits for RCU callbacks with `rcu_barrier()`, logs passed/run totals, and returns `0` only if all counted tests passed.

## Dependencies

The module depends on `<linux/maple_tree.h>`, module infrastructure, RCU callback draining, xarray value encoding through `xa_mk_value()`, and Maple Tree debug helpers when available. Some allocation-range tests are compiled only for `CONFIG_64BIT`.

## Integration Points

This test is a direct consumer of the public Maple Tree API: `mt_init_flags()`, `mtree_insert()`, `mtree_store_range()`, `mtree_insert_range()`, `mtree_load()`, `mtree_erase()`, `mtree_alloc_range()`, `mtree_alloc_rrange()`, Maple Advanced State iteration/storage helpers used inside the check functions, and `mtree_destroy()`. It also acts as a regression corpus for historical fuzzer and boundary cases.

## Risks

The file is very broad and mixes correctness checks with optional benchmarks controlled by source-level defines. Enabling a benchmark skips the normal correctness suite. Expected behavior can differ on 32-bit builds because high allocation-range tests are excluded. Failure accounting is macro-driven, so tests that only log without incrementing `MT_BUG_ON()` would not affect the final pass count.

## Test and Build Signals

The key runtime signal is `maple_tree: <passed> of <run> tests passed`. Init returns `0` only when those counts match; otherwise it returns `-EINVAL`. Build success requires Maple Tree APIs and, for full coverage, a 64-bit configuration. Kernel logs include detailed failure function/line information from `MT_BUG_ON()`.
