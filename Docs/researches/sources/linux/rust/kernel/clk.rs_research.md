# Research: sources/linux/rust/kernel/clk.rs

## Purpose

This file provides clock-related Rust abstractions. It always defines a `Hertz` frequency unit and, when `CONFIG_COMMON_CLK` is enabled, wraps reference-counted C `struct clk` pointers through `Clk` and `OptionalClk`.

## Important APIs/data structures

- `Hertz(c_ulong)` represents frequencies and provides `from_khz`, `from_mhz`, `from_ghz`, `as_hz`, `as_khz`, `as_mhz`, and `as_ghz`.
- `Clk` wraps `*mut bindings::clk` and exposes `get`, `as_raw`, `enable`, `disable`, `prepare`, `unprepare`, `prepare_enable`, `disable_unprepare`, `rate`, and `set_rate`.
- `OptionalClk` wraps a `Clk` obtained through `clk_get_optional` and dereferences to `Clk`.

## Control flow

`Hertz` performs simple unit multiplication and division. `Clk::get` maps an optional connection ID to a C string pointer, calls `clk_get`, converts error pointers, and stores the returned clock. Methods delegate to the corresponding C clock APIs and convert integer return values to `Result` where applicable. `Drop` calls `clk_put`. `OptionalClk::get` follows the same pattern using `clk_get_optional`.

## Dependencies

The file depends on `ffi::c_ulong`; conditionally on `bindings`, `Device`, error helpers, `CStr`, `Deref`, and raw pointer utilities under `CONFIG_COMMON_CLK`.

## Integration points

`cpufreq.rs` imports `Hertz` unconditionally and `Clk` conditionally for policy clock setup. Device drivers can use `Clk` to manage clock prepare/enable state and rate programming while relying on Rust drop for `clk_put`.

## Risks

`Hertz::from_*` uses unchecked multiplication in `c_ulong`; overflow behavior follows Rust/kernel build settings and should be considered by callers. `Clk` drop only releases the reference; it does not automatically disable or unprepare clocks, so users must balance enable/prepare operations manually. `Policy::set_clk` in `cpufreq.rs` documents that returned `Clk` must outlive C usage.

## Test/build signals

There are doc examples for `Hertz`, `Clk`, and `OptionalClk`, but no local tests. Common clock APIs are compiled only when `CONFIG_COMMON_CLK` is enabled.
