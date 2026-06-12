# Research: sources/linux/include/linux/clk.h

## Purpose
This header is the consumer-facing Linux clock API. Device drivers include it to acquire clocks, prepare and enable them, change rates, inspect clock properties, use bulk operations, and register for rate-change notifications.

## Important APIs/Data Structures
Important structures are `struct clk`, `struct clk_bulk_data`, `struct clk_notifier`, and `struct clk_notifier_data`. Public APIs include `clk_get()`, `devm_clk_get*()`, `clk_prepare()`, `clk_enable()`, `clk_disable()`, `clk_unprepare()`, `clk_set_rate()`, `clk_get_rate()`, `clk_round_rate()`, notifier registration, phase and duty-cycle helpers, and bulk get/prepare/enable/disable/put variants.

## Control Flow
A consumer obtains one or more clock handles, prepares clocks in sleepable context, enables clocks when hardware must run, optionally adjusts rates or parents, then disables and releases handles. Rate changes may notify registered callbacks with `PRE_RATE_CHANGE`, `POST_RATE_CHANGE`, or `ABORT_RATE_CHANGE`. Managed `devm_` helpers bind release or disable work to device lifetime.

## Dependencies
The header depends on `linux/err.h`, `linux/kernel.h`, `linux/notifier.h`, `struct device`, `struct device_node`, and common kernel error conventions. Many APIs compile to stubs when `CONFIG_HAVE_CLK`, `CONFIG_HAVE_CLK_PREPARE`, or `CONFIG_COMMON_CLK` are disabled.

## Integration Points
The API is consumed by nearly all clock-using drivers and is backed by provider registration from `clk-provider.h`. Device tree, firmware, and clkdev lookup paths can all satisfy `clk_get()` requests. Bulk APIs integrate with multi-clock devices and managed device teardown.

## Risks
Prepare/unprepare and enable/disable counts must be balanced. `clk_enable()` may run in atomic context, but `clk_prepare()` must not. Optional clock helpers can return NULL by design, while mandatory helpers use `ERR_PTR`; mixing those conventions creates bugs. Exclusive-rate APIs can block indirect provider rate changes until released.

## Test/Build Signals
Build behavior varies strongly with clock config options because many functions become static stubs. Runtime signals include `-ENOENT`, `-ENOTSUPP`, or `ERR_PTR` returns from lookup/configuration, notifier callback results during rate changes, and correct cleanup from managed bulk helpers.
