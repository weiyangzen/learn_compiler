# Research: sources/linux/rust/kernel/opp.rs

## Purpose

This file wraps the Linux Operating Performance Points subsystem for Rust drivers. It exposes typed units, dynamic OPP creation, OPP-table lookup and configuration, optional cpufreq table creation, and callbacks for clock/regulator configuration.

## Important APIs/Data Structures

`MicroVolt` and `MicroWatt` wrap `c_ulong` units. `Data` wraps `dev_pm_opp_data` for dynamic OPP creation, and `Token` removes that dynamic OPP on drop. `SearchType` selects exact, floor, or ceiling lookup behavior.

`ConfigOps` is a vtable trait for optional `config_clks` and `config_regulators` callbacks. `Config<T>` stores property names, clock names, regulator names, supported hardware, and required devices before calling `dev_pm_opp_set_config`; `ConfigToken` clears that configuration on drop.

`Table` owns a reference to `struct opp_table` and tracks whether OF, energy-model, or cpumask setup must be undone. `OPP` wraps `struct dev_pm_opp` and implements `AlwaysRefCounted`. Under `CONFIG_CPU_FREQ`, `FreqTable` owns a generated cpufreq frequency table and frees it on drop.

## Control Flow

Dynamic OPP creation starts with `Data::new`, then `add_opp`, which calls `dev_pm_opp_add_dynamic`; `Token::drop` calls `dev_pm_opp_remove`. Configuration uses builder-style setters that reject duplicate or empty list state, converts Rust `CString` vectors into null-terminated C pointer arrays, installs optional callback pointers, and returns a cleanup token.

Table acquisition comes from `from_dev`, `from_of`, or `from_of_cpumask`. Query and mutation methods delegate to `dev_pm_opp_*` helpers. Lookup methods convert ERR_PTR results with `from_err_ptr` and return `ARef<OPP>`. `Table::drop` first releases the table reference, then conditionally unregisters energy model and removes OF/cpumask tables.

## Dependencies

The module depends on `bindings` for OPP, regulator, cpufreq, and energy-model functions; `clk::Hertz`; `cpumask`; `device::Device`; `CString`; `KVec`; `ARef`; `AlwaysRefCounted`; and error conversion helpers.

## Integration Points

Rust drivers use this after acquiring a `Device` or `ARef<Device>` from bus abstractions. It integrates with cpufreq when enabled, device tree when `CONFIG_OF` is enabled, and the energy model when both OF and energy-model support are enabled. Config callbacks cross from C into Rust and wrap raw `device`, `opp_table`, and `dev_pm_opp` pointers.

## Risks

Lifetime and reference ownership are the main risks. `from_raw_table`, `from_raw_opp_owned`, and callback wrappers rely on C-provided pointers and refcount ownership being exactly as documented. `Table::drop` ordering is delicate because it combines a table reference with side effects for OF/cpumask registration. The builder's C pointer arrays are stack-local to `set`; the code relies on OPP core not retaining those pointers after `dev_pm_opp_set_config`. Callback default methods deliberately build-error when installed without implementation.

## Test/Build Signals

Rustdoc examples cover dynamic OPPs, configuration, table lookup, and setting rates. Conditional compilation around `CONFIG_OF`, `CONFIG_CPU_FREQ`, and `CONFIG_ENERGY_MODEL` is a key build signal. Runtime error paths map C return values through `to_result` and ERR_PTR conversion.
