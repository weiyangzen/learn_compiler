# Research: sources/linux/rust/kernel/cpu.rs

## Purpose

This file defines generic CPU identifier helpers and a way to obtain a CPU device pointer. It wraps CPU numbers in a checked `CpuId` type.

## Important APIs/data structures

- `nr_cpu_ids()` returns the maximum possible CPU count, either from `bindings::NR_CPUS` for fixed configurations or the C global `nr_cpu_ids`.
- `CpuId(u32)` represents a CPU in `0..nr_cpu_ids()`.
- Constructors include unsafe unchecked `from_i32_unchecked`/`from_u32_unchecked` and checked `from_i32`/`from_u32`.
- `CpuId::as_u32` and `From<CpuId> for u32/i32` expose numeric forms.
- `CpuId::current()` wraps `raw_smp_processor_id()`.
- `unsafe from_cpu(cpu)` returns the static CPU `Device` or `ENODEV`.

## Control flow

Checked constructors reject negative or out-of-range inputs and otherwise create `CpuId`. Unchecked constructors only debug-assert validity. `current` trusts the raw SMP processor ID as valid. `from_cpu` calls `get_cpu_device`, maps null to `ENODEV`, and casts the result to a Rust `Device`.

## Dependencies

The file depends on `bindings`, `device::Device`, `error::Result`, and `ENODEV`.

## Integration points

`CpuId` is consumed by `cpumask.rs` and `cpufreq.rs` to avoid passing arbitrary integers into CPU-related C APIs. `from_cpu` connects CPU IDs to generic device APIs, with explicit hotplug lifetime caveats.

## Risks

`CpuId::current()` can become stale under preemption or migration, as the documentation notes. `from_cpu` is unsafe because C does not refcount CPU devices; callers must account for CPU hot-unplug and unregister notifications. Unchecked constructors must only be used when C guarantees validity.

## Test/build signals

The file has doc examples for `CpuId` construction and no local tests. Build behavior depends on CPU configuration cfgs selecting fixed or dynamic CPU count.
