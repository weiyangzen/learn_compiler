# Research: sources/linux/drivers/clk/clk-bulk.c

## Purpose
Provides convenience helpers for acquiring, releasing, preparing, enabling, and disabling sets of clocks as `struct clk_bulk_data[]`.

## Important APIs/data structures
- `of_clk_bulk_get()` and `of_clk_bulk_get_all()` build bulk lists from device-tree clock phandles.
- `clk_bulk_get()`, `clk_bulk_get_optional()`, and `clk_bulk_get_all()` are public acquisition helpers.
- `clk_bulk_prepare()`, `clk_bulk_enable()`, `clk_bulk_unprepare()`, and `clk_bulk_disable()` perform ordered bulk state transitions.
- `struct clk_bulk_data` entries carry the per-clock `id` and `clk`.

## Control flow
- Acquisition helpers clear all slots first, then walk clocks in order and unwind with `clk_bulk_put()` on the first failure.
- Optional getters treat `-ENOENT` as a skipped slot instead of a fatal error.
- `clk_bulk_get_all()` derives the count from `of_clk_get_parent_count()` and allocates one contiguous array.
- Prepare and enable paths iterate forward; failure triggers reverse-order rollback through the matching unprepare or disable helper.

## Dependencies
- CCF consumer APIs such as `clk_get()`, `of_clk_get()`, `clk_prepare()`, and `clk_enable()`.
- Device-tree accessors for `clock-names` and parent counting.
- `CONFIG_HAVE_CLK_PREPARE` gates the prepare/unprepare interfaces.

## Integration points
- Exported symbols are used broadly by drivers that need multiple clocks but do not want per-clock cleanup code.
- Device-tree oriented callers can use `clk_bulk_get_all()` for simple “all parents” consumption.

## Risks
- The “get all” path assumes OF parent count is the right acquisition cardinality, which is convenient but coarse if the node has unused phandles.
- Optional acquisition can leave sparse arrays with `NULL` clock pointers, so callers must use the bulk helpers rather than hand-iterating unsafely.
- Errors are logged with `pr_err()` in several paths, which can be noisy for repeated probe deferrals or bulk failures.

## Test/build signals
- No dedicated tests are present in this file.
- Stable API surface is signaled by many exported symbols, including GPL-only variants for optional and prepare/enable helpers.
- Build-time coverage depends on `CONFIG_HAVE_CLK_PREPARE` for part of the interface.
