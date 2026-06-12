# Research: sources/linux/rust/kernel/cpufreq.rs

## Purpose

This file provides Rust abstractions for Linux CPU frequency scaling drivers. It wraps cpufreq policies, frequency tables, relations, driver callbacks, and registration with the cpufreq core.

## Important APIs/data structures

- `flags` exposes cpufreq driver flag constants such as `NEED_UPDATE_LIMITS`, `IS_COOLING_DEV`, and `NEED_INITIAL_FREQ_CHECK`.
- `Relation` models low/high/closest target selection plus the efficient bit and converts to/from C relation values.
- `PolicyData` wraps `cpufreq_policy_data` and provides `generic_verify`.
- `TableIndex` is an unsafe validity marker for frequency table entries.
- `Table`, `TableBuilder`, and `TableBox` wrap borrowed and owned `cpufreq_frequency_table` arrays.
- `Policy` wraps `cpufreq_policy` and exposes CPU, min/max/current/suspend frequencies, generic helpers, CPU masks, optional clock setup, fast-switch flags, latency/delay fields, frequency table pointers, and private driver data.
- `Driver` defines the Rust cpufreq driver callback trait with mandatory `init` and `verify` plus many optional vtable methods.
- `Registration<T>` owns a mutable C `cpufreq_driver`, registers it, and unregisters on drop.

## Control flow

`TableBuilder` accumulates entries in a `KVec`, appends the terminal sentinel entry in `to_table`, and pins the vector in `TableBox`. `Policy` methods directly read or mutate C policy fields, with explicit unsafe setters for externally owned table and clock lifetimes. Private policy data is transferred through `ForeignOwnable::into_foreign`, recovered by `clear_data`, and borrowed through `data`.

`Registration::new` copies a static vtable into a boxed `UnsafeCell` because the C core mutates driver fields, then calls `cpufreq_register_driver`. The static vtable selects optional callbacks based on `#[vtable]` generated `T::HAS_*` constants. `init_callback` calls `T::init` and stores returned policy data; `exit_callback` clears data and passes ownership to `T::exit`. Other callbacks wrap raw C pointers as `Policy` or `PolicyData`, translate relations/table indices where needed, call the Rust trait method, and convert errors through `from_result`. `get` and `bios_limit` callbacks obtain a temporary `PolicyCpu` with `cpufreq_cpu_get` and release it on drop.

## Dependencies

The file depends on `Hertz`, `CpuId`, `cpumask`, `Device<Bound>`, `devres`, error helpers, C integer types, `ForeignOwnable`, `Opaque`, `KVec`, `KBox`, `GFP_KERNEL`, `UnsafeCell`, `Pin`, pointer utilities, `#[vtable]`, and conditionally `Clk`/OPP support.

## Integration points

Platform or other bus drivers can call `Registration::<T>::new()` or `new_foreign_owned` to register a cpufreq driver and tie lifetime to devres. `Policy::cpus` integrates with `cpumask.rs`; `Policy::set_clk` integrates with `clk.rs`; table building depends on `alloc/kvec.rs`; CPU lookups depend on `cpu.rs`.

## Risks

Frequency conversions store table entries in kHz as `u32`, so callers must avoid unsupported rates. `TableIndex::new`, `Policy::set_freq_table`, and `Policy::set_clk` are unsafe because the C core later uses those pointers. `init_callback` can leave policy state partially initialized if driver data setup fails after `T::init`. Optional callbacks default to `build_error!`, so a callback must only be installed when implemented. `copy_name` build-asserts name length, making too-long names a compile-time failure. `get_callback` returns 0 on policy acquisition or driver errors, which follows C callback shape but loses error detail.

## Test/build signals

There are no local tests. The file has extensive doc examples for tables, policy setup, and driver registration. Build signals include vtable optional callback detection, `CPUFREQ_NAME_LEN` compile-time assertion, and cfg-gated common-clock/OPP paths.
