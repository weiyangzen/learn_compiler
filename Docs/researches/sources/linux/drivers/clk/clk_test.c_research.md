# Research: sources/linux/drivers/clk/clk_test.c

## Purpose
`clk_test.c` is the main KUnit validation suite for the Linux common clock framework core. It constructs synthetic clock providers, muxes, parent hierarchies, OF overlays, and consumer devices to verify that `clk.c` handles rate changes, parent selection, notifier delivery, DT defaults, and registration metadata correctly.

## Important APIs/data structures
- Local fake provider contexts:
  - `struct clk_dummy_context`: simple `clk_hw` plus mutable `rate`.
  - `struct clk_multiple_parent_ctx`: two parent clocks, one mux `clk_hw`, and `current_parent`.
  - `struct clk_single_parent_ctx`, `struct clk_single_parent_two_lvl_ctx`, `struct clk_leaf_mux_ctx`, `struct clk_mux_notifier_ctx`, `struct clk_assigned_rates_context`: targeted fixtures for specific topology or notifier scenarios.
- Fake `clk_ops` tables:
  - `clk_dummy_rate_ops`, `clk_dummy_maximize_rate_ops`, `clk_dummy_minimize_rate_ops` for different `determine_rate()` behaviors.
  - `clk_dummy_single_parent_ops`, `clk_multiple_parents_mux_ops`, `clk_multiple_parents_no_reparent_mux_ops`, and leaf-mux ops to exercise mux and parent-propagation semantics.
- Initialization helpers such as `clk_test_init_with_ops()`, `clk_assigned_rates_test_init()`, and platform/OF helper scaffolding.
- Parameterized test-case descriptors:
  - `struct clk_register_clk_parent_data_test_case`
  - `struct clk_assigned_rates_test_param`
- Final suite registration via `kunit_test_suites(...)` aggregates all focused suites into one module.

## Control flow
- Basic rate suites initialize a dummy clock with `clk_hw_register()`, obtain a consumer with `clk_hw_get_clk()`, then assert behavior for `clk_get_rate()`, `clk_set_rate()`, and `clk_round_rate()`.
- Uncached tests set `CLK_GET_RATE_NOCACHE` and mutate the backing rate directly to confirm the framework bypasses cached `core->rate` when required.
- Parent/mux suites create one or more parent clocks, register a mux with `__clk_mux_determine_rate_closest` or no-reparent logic, then verify parent switching, transparent orphan behavior, and two-level topology recalculation paths.
- Range suites repeatedly apply `clk_set_rate_range()`, `clk_set_min_rate()`, and `clk_set_max_rate()` to validate clamping, invalid/disjoint range rejection, and consistency between round/set/get paths under minimizing/maximizing providers.
- Notifier tests register a `notifier_block`, trigger `clk_set_parent()`, and wait on queues to confirm both pre- and post-rate notifications carry correct old/new rates.
- Parent-data suites apply OF overlays, construct clocks using `struct clk_parent_data`, and verify parent resolution precedence across `hw`, `fw_name`, `name`, and `index` for both `of_clk_hw_register()` and `clk_hw_register(dev, ...)`.
- Assigned-rate suites apply overlay variants, register providers, publish them with `of_clk_add_hw_provider_kunit()`, optionally run `of_clk_set_defaults()` on consumers, and check whether assigned-clock-rates properties correctly set or skip rates.
- Metadata suites verify `clk_hw_get_dev()` and `clk_hw_get_of_node()` for device-backed, node-backed, and NULL-backed registration paths.

## Dependencies
- Core clock headers: `linux/clk.h`, `linux/clk-provider.h`, `linux/clk/clk-conf.h`, and local private header `clk.h`.
- KUnit infrastructure: `kunit/test.h`, `kunit/clk.h`, `kunit/of.h`, `kunit/platform_device.h`.
- Device Tree overlay fixtures from `kunit_clk_assigned_rates.h` and overlay declarations referenced through `OF_OVERLAY_DECLARE(...)`.
- Shared name constants from `clk_parent_data_test.h`.
- Platform-device and OF subsystems to emulate consumer/provider registration contexts.

## Integration points
- Directly exercises exported logic from `sources/linux/drivers/clk/clk.c`; this file is effectively the regression net for the common clock core.
- Reuses helper wrappers from `clk_kunit_helpers.c` to manage registration, provider publication, consumer acquisition, and teardown.
- Touches both provider-facing APIs (`clk_hw_register`, `of_clk_add_hw_provider`) and consumer-facing APIs (`clk_get_rate`, `clk_set_parent`, `clk_set_rate_range`, notifiers, DT defaults`).
- Serves as documentation-by-example for how in-tree tests can synthesize clock topologies without real hardware.

## Risks
- The suite uses many synthetic providers with intentionally simplified `clk_ops`; if CCF behavior changes in ways the fakes do not model, tests may miss hardware-specific regressions.
- Several cases depend on DT overlays and exact property names. Breakage in overlay fixtures can look like framework regressions even when the core is correct.
- Waitqueue-based notifier tests use timeouts and can become flaky if notifier dispatch or test scheduling semantics change.
- Parameterized precedence tests assume the core’s parent lookup priority order; changing that policy requires coordinated updates to both implementation and expected fixtures.

## Test/build signals
- This file is itself the strongest build/test signal for the listed clock sources: it defines suites for basic rates, uncached rates, multi-parent muxes, no-reparent muxes, notifier delivery, orphan handling, rate ranges, parent-data precedence, assigned-clock-rates DT handling, and `clk_hw` device/node metadata.
- The aggregated `kunit_test_suites(...)` registration makes it clear that a broad KUnit run of the clock framework should include all these behaviors in one module build.
- The module metadata (`MODULE_DESCRIPTION`, `MODULE_LICENSE`) shows it is a first-class in-tree test artifact rather than ad hoc local validation code.
