# Research: sources/linux/lib/test_xarray.c

## Purpose
This file is a loadable kernel test module for the XArray API. It stress-tests normal stores, erases, lookups, allocation helpers, mark propagation, multi-index entries, advanced `xas_*` state operations, range creation, splitting, movement, workingset-style shadow entries, accounting, and cleanup invariants.

## Important APIs/data structures
Important data structures are `struct xarray`, `struct xa_state`, `struct xa_node`, XArray marks (`XA_MARK_0` through `XA_MARK_2`), internal entries such as `XA_RETRY_ENTRY`, and the global `DEFINE_XARRAY(array)`. Helper wrappers include `xa_mk_index()`, `xa_store_index()`, `xa_insert_index()`, `xa_alloc_index()`, `xa_erase_index()`, and the local `xa_store_order()` helper for multi-index entries.

The test directly exercises public APIs such as `xa_store()`, `xa_load()`, `xa_erase()`, `xa_insert()`, `xa_alloc()`, `xa_reserve()`, `xa_cmpxchg()`, `xa_find()`, `xa_find_after()`, `xa_for_each()`, `xa_store_range()`, `xa_destroy()`, `xa_empty()`, `xa_get_mark()`, and `xa_set_mark()`. It also uses advanced state APIs including `XA_STATE`, `XA_STATE_ORDER`, `xas_lock()`, `xas_store()`, `xas_find()`, `xas_for_each()`, `xas_for_each_marked()`, `xas_next()`, `xas_prev()`, `xas_pause()`, `xas_create_range()`, `xas_split()`, `xas_try_split()`, `xas_nomem()`, and `xas_error()`.

## Control flow
`module_init(xarray_checks)` runs the full suite. `xarray_checks()` calls the many `check_*()` routines against the global `array`, verifies `tests_run == tests_passed`, prints summary output, and returns an error if any `XA_BUG_ON()` assertion failed. `module_exit(xarray_exit)` destroys the global array.

The check routines are grouped by behavior: error encoding and retry handling, load/store/erase, marks, insertion and compare-exchange, reservation, multi-index storage, allocation, iteration/find paths, cursor movement, range creation/store, splitting, alignment, workingset callbacks, node accounting, order queries, and destroy semantics. Conditional sections under `CONFIG_XARRAY_MULTI` expand coverage for multi-order entries and split/range behavior.

## Dependencies
The file includes `<linux/xarray.h>` and `<linux/module.h>`. It relies on XArray internals exposed to tests, RCU read-side sections, kernel allocation flags, list helpers for shadow node tracking, `CONFIG_XARRAY_MULTI`, and optional `XA_DEBUG` behavior. It is not a KUnit suite; it is a module-style self-test.

## Integration points
The test is integrated as the `"XArray API test module"` via `module_init`/`module_exit`. It validates low-level semantics used by page cache, ID allocation, workingset/shadow-node accounting, and other kernel users of XArray. Its local `xa_store_order()` comment notes that no non-test user currently needs that public wrapper because multi-slot users use the advanced API.

## Risks
The file depends heavily on internal XArray behavior, so legitimate internal representation changes can require coordinated test updates. The many loops over indices, orders, and ranges can be expensive. Some behavior is configuration-dependent, especially multi-index coverage. Assertions are implemented through `XA_BUG_ON()` and may dump stacks in-kernel rather than producing structured KUnit diagnostics.

## Test/build signals
Passing means `xarray_checks()` finishes with all `XA_BUG_ON()` checks counted as passed and an empty/destroyed array after each scenario. Build success requires XArray APIs and module support. Multi-index paths are only fully covered when `CONFIG_XARRAY_MULTI` is enabled.
