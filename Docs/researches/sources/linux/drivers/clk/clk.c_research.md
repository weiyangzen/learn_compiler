# Research: sources/linux/drivers/clk/clk.c

## Purpose
`clk.c` is the implementation core for Linux Common Clock Framework (CCF) consumer/provider behavior. It owns clock registration, topology management, enable/prepare reference counting, rate negotiation and propagation, notifier dispatch, runtime-PM coordination, debugfs exposure, and Device Tree provider/consumer lookup. In practice this file is the policy and lifecycle engine behind `struct clk_hw` providers and `struct clk` consumer handles.

## Important APIs/data structures
- `struct clk_core`: internal node for each registered clock. It caches provider ops, parent mapping, topology links, current and requested rates, prepare/enable/protect refcounts, duty/phase/accuracy state, and consumer list membership.
- `struct clk`: opaque consumer-facing handle bound to one `clk_core`, plus consumer-side min/max range and exclusivity state.
- `struct clk_parent_map`: per-parent cache entry used to resolve parent relationships by `hw`, firmware name, plain name, or index.
- Registration and lookup APIs: `clk_register()`, `clk_hw_register()`, `of_clk_hw_register()`, `clk_unregister()`, `clk_hw_unregister()`, `clk_hw_get_clk()`, `clk_hw_create_clk()`, `of_clk_get()`, `of_clk_get_by_name()`, `of_clk_get_hw()`.
- Usage APIs: `clk_prepare()`, `clk_unprepare()`, `clk_enable()`, `clk_disable()`, `clk_prepare_enable()` path via internal helpers, `clk_get_rate()`, `clk_set_rate()`, `clk_round_rate()`, `clk_set_parent()`, `clk_set_rate_range()`, `clk_set_phase()`, `clk_set_duty_cycle()`.
- Provider-facing rate helpers: `clk_hw_init_rate_request()`, `clk_hw_forward_rate_request()`, `__clk_determine_rate()`, `__clk_mux_determine_rate()`, `__clk_mux_determine_rate_closest()`, `clk_hw_determine_rate_no_reparent()`.
- DT/provider APIs: `of_clk_add_provider()`, `of_clk_add_hw_provider()`, `devm_of_clk_add_hw_provider()`, `of_clk_del_provider()`, `of_clk_parent_fill()`, `of_clk_detect_critical()`, `of_clk_init()`.

## Control flow
- Registration flow starts in `__clk_register()`: it consumes `hw->init`, allocates `clk_core`, copies metadata, populates parent descriptors, creates the provider-owned `hw->clk` consumer, then calls `__clk_core_init()`.
- `__clk_core_init()` validates provider ops combinations, optionally runs `.init`, resolves an initial parent, inserts the clock into root/orphan/child lists and the global hash, computes accuracy/phase/duty/rate, enables critical clocks, and finally reparents eligible orphans.
- Consumer acquisition flows through `clk_hw_create_clk()` or DT helpers, which allocate a `struct clk`, take a module reference, increment the core kref, and link the consumer into `core->clks`.
- Prepare/enable split is enforced by separate recursive paths: `clk_core_prepare()` walks upward under `prepare_lock`, obtains runtime PM refs, prepares parents first, calls provider `.prepare`, increments `prepare_count`, and applies rate protection for `CLK_SET_RATE_GATE`; `clk_core_enable()` walks upward under `enable_lock`, requires prior preparation, enables parents first, calls provider `.enable`, and increments `enable_count`.
- Rate changes enter through `clk_set_rate()`, which grabs `prepare_lock`, temporarily removes exclusivity protection when needed, then calls `clk_core_set_rate_nolock()`. That function simulates an unprotected round request, rejects protected direct writes, computes the topmost affected node with `clk_calc_new_rates()`, sends `PRE_RATE_CHANGE` notifications, executes hardware updates with `clk_change_rate()`, and emits `POST_RATE_CHANGE` or abort notifiers.
- Parent changes run through `clk_core_set_parent_nolock()` and `__clk_set_parent()`. The code stages migration with `__clk_set_parent_before()`, updates topology under `enable_lock`, invokes provider `.set_parent`, and then rebalances prepare/enable state in `__clk_set_parent_after()`.
- DT lookup flow is `of_parse_clkspec()` -> provider list scan in `of_clk_get_hw_from_clkspec()` -> provider callback (`get_hw` preferred, deprecated `get` fallback) -> conversion to `struct clk` via `clk_hw_create_clk()`.
- Unregistration via `clk_unregister()` swaps in `clk_nodrv_ops` for stale consumers, optionally calls provider `.terminate`, reparents children to orphan state, evicts cached parent pointers across the tree, removes hash/list membership, warns on outstanding prepare/protect counts, and drops the final kref.

## Dependencies
- Kernel clock interfaces from `linux/clk.h`, `linux/clk-provider.h`, `linux/clkdev.h`, and local declarations in `drivers/clk/clk.h`.
- Core kernel primitives: mutexes, spinlocks, hlist/list/hashtable helpers, krefs, module refcounting, memory allocation, notifier chains, tracepoints, and debugfs.
- Device Tree support for phandle parsing, provider registration, `clock-ranges`, and legacy `clock-critical` handling.
- Runtime PM via `pm_runtime_resume_and_get()` / `pm_runtime_put_sync()`.
- Build-time optional subsystems: `CONFIG_OF`, `CONFIG_DEBUG_FS`, and trace events in `trace/events/clk.h`.

## Integration points
- Clock providers integrate by supplying `struct clk_hw` plus `struct clk_ops`; this file enforces valid op combinations and drives every callback ordering.
- Clock consumers use the exported `clk_*` APIs and receive opaque `struct clk` handles linked back into provider-owned `clk_core` objects.
- Device Tree clock controllers register with `of_clk_add_hw_provider()` or the deprecated `of_clk_add_provider()`, after which generic consumers can resolve clocks by phandle, index, or `clock-names`.
- Power-management code interacts through runtime-PM wrapping and suspend/resume context helpers `clk_save_context()` / `clk_restore_context()`.
- Notifier users depend on `clk_notifier_register()` and rate-change sequencing around `PRE_RATE_CHANGE`, `POST_RATE_CHANGE`, and `ABORT_RATE_CHANGE`.
- Debug and observability integrate through tracepoints and optional debugfs summaries/dump/state knobs.

## Risks
- Locking is split across recursive `prepare_lock` and `enable_lock` domains with owner/refcount recursion tracking; changes here can easily create deadlocks or cross-lock ordering bugs.
- Rate propagation is topology-sensitive: incorrect `determine_rate`, parent index resolution, or subtree speculation can leave cached `rate`, `req_rate`, and parent state inconsistent.
- Unregistration is deliberately tolerant of live consumers by installing `clk_nodrv_ops`; provider authors that assume consumers vanish first can still expose `-ENXIO` runtime failures.
- DT parent resolution has multiple precedence rules (`hw`, `fw_name`, `name`, `index`) plus orphan reparenting; regressions often surface only with partially registered trees.
- Runtime PM aggregation (`clk_pm_runtime_get_all()`) exists to avoid prepare-lock deadlocks during disable-unused walks; altering that ordering is high risk.
- Critical clocks and protection counts make refcount leaks visible only late, often during unregister or suspend paths.

## Test/build signals
- `sources/linux/drivers/clk/clk_test.c` is the main KUnit consumer of this implementation and exercises rate reads/writes, uncached clocks, mux parent changes, orphan reparenting, range constraints, notifier behavior, parent-data lookup precedence, assigned-rate DT defaults, and `clk_hw_get_dev()` / `clk_hw_get_of_node()`.
- `sources/linux/drivers/clk/clk_kunit_helpers.c` provides test-managed wrappers around registration, provider registration, acquisition, and enable/disable lifetimes, indicating the intended usage patterns of the exported APIs.
- `clk.c` exports a large surface with `EXPORT_SYMBOL_GPL`, so build breakage here tends to propagate broadly across provider drivers and KUnit suites.
