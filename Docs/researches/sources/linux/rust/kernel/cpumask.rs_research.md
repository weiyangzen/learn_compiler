# Research: sources/linux/rust/kernel/cpumask.rs

## Purpose

This file provides Rust abstractions for C CPU masks. It supports borrowed `Cpumask` references over existing C memory and owned `CpumaskVar` values that adapt to offstack or inline kernel configurations.

## Important APIs/data structures

- `Cpumask` is a transparent wrapper over `bindings::cpumask`.
- `unsafe from_raw_mut` and `from_raw` borrow existing C masks.
- `as_raw` returns the C pointer.
- Mask operations include `set`, `clear`, `test`, `setall`, `empty`, `full`, `weight`, and `copy`.
- `CpumaskVar` either stores `NonNull<Cpumask>` under `CONFIG_CPUMASK_OFFSTACK` or an inline `Cpumask` otherwise.
- `CpumaskVar::new_zero`, unsafe `new`, `from_raw_mut`, `from_raw`, and `try_clone` manage owned or borrowed mask variables.

## Control flow

Borrowed constructors cast raw C pointers to Rust wrapper references under caller-provided lifetime guarantees. `Cpumask` methods delegate directly to C cpumask APIs. `CpumaskVar::new_zero` allocates or initializes a zeroed mask depending on configuration; unsafe `new` may return uninitialized inline/offstack storage. `try_clone` allocates a new mask and copies source bits. `Deref`/`DerefMut` expose the underlying `Cpumask`; drop frees offstack masks when that configuration is enabled.

## Dependencies

The file depends on allocation flags and errors, `CpuId`, prelude items including `GFP_KERNEL`, `Opaque`, `Deref`/`DerefMut`, and conditionally `ptr`/`NonNull` plus C allocation/free bindings.

## Integration points

`cpufreq.rs` uses `Cpumask` to expose policy CPU masks. Other Rust kernel code can use `CpuId`-typed methods rather than raw integers when mutating or testing CPU masks.

## Risks

`set` and `clear` are explicitly non-atomic despite names that might resemble C atomic operations. Unsafe borrowed constructors require valid and sufficiently long-lived C mask storage. `CpumaskVar::new` can create uninitialized masks, so callers must initialize before use. Offstack allocation return values are represented through null checks and `AllocError`.

## Test/build signals

No local tests are defined. The doc example covers zero allocation, setting/testing CPUs, weight, and cloning. Build behavior differs under `CONFIG_CPUMASK_OFFSTACK`.
