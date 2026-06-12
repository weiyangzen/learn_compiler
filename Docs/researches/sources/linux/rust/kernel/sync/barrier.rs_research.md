# Research: sources/linux/rust/kernel/sync/barrier.rs

## Purpose

This file exposes Rust wrappers for LKMM memory barriers. It provides full, write, and read SMP barriers plus an internal compiler barrier fallback.

## Important APIs and Data Structures

The APIs are `smp_mb`, `smp_wmb`, `smp_rmb`, and crate-private `barrier`. There are no persistent data structures; each function is a direct synchronization primitive.

## Control Flow

`barrier` emits an empty inline assembly block, which acts as a compiler barrier. Each public SMP barrier checks `cfg!(CONFIG_SMP)`: on SMP kernels it calls the corresponding C binding, while non-SMP builds fall back to the compiler barrier.

## Dependencies

The module depends on `core::arch::asm!` and generated bindings for `smp_mb`, `smp_wmb`, and `smp_rmb`.

## Integration Points

Low-level synchronization code and atomic abstractions can call these barriers where explicit LKMM ordering is needed outside higher-level atomic operations or locks.

## Risks

Barriers only order memory; they do not provide mutual exclusion or object lifetime guarantees. The non-SMP fallback prevents compiler reordering but does not emit CPU barriers, matching kernel expectations for uniprocessor builds.

## Test and Build Signals

There are no local tests. Build validation depends on architecture inline assembly support and availability of SMP barrier bindings.
