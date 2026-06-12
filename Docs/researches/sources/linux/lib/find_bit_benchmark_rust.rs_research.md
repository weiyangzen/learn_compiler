# Research: sources/linux/lib/find_bit_benchmark_rust.rs

## Purpose

`find_bit_benchmark_rust.rs` is a Rust kernel module that benchmarks Rust `BitmapVec` traversal methods analogous to the C find-bit benchmark.

## Important APIs and Data Structures

- `BITMAP_LEN` and `SPARSENESS` mirror the C benchmark sizing.
- `struct Benchmark` implements `kernel::Module`.
- `test_next_bit()` times `BitmapVec::next_bit()`.
- `test_next_zero_bit()` times `BitmapVec::next_zero_bit()`.
- `find_bit_test()` builds random and sparse `BitmapVec` inputs and runs the tests.

## Control Flow

Module initialization calls `find_bit_test()`. The random phase allocates a bitmap with `GFP_KERNEL`, fills it randomly, and times set-bit and zero-bit iteration. The sparse phase allocates a fresh bitmap, sets `BITMAP_LEN / SPARSENESS` random positions using the kernel binding for bounded random values, and repeats the traversal tests. Each traversal advances from the returned index plus one and breaks at `BITMAP_LEN` to satisfy hardened bounds. Initialization returns `EINVAL` deliberately so insertion can be repeated.

## Dependencies

The module depends on Rust-for-Linux prelude/module support, `BitmapVec`, kernel allocation flags, time `Instant<Monotonic>`, print macros, the `__get_random_u32_below` binding, and kernel error codes.

## Integration Points

It integrates with the kernel Rust module system and benchmarks the Rust bitmap API against kernel timing/logging infrastructure.

## Risks

Allocation failures panic through `expect()`. Random sparse setup can set the same bit more than once, so actual density may be lower than requested. Results are benchmark-only and vary by configuration, especially `CONFIG_RUST_BITMAP_HARDENED`.

## Test and Build Signals

Signals include successful Rust module build, benchmark log lines for random and sparse phases, no bounds violations in hardened mode, and the expected `EINVAL` module init result after measurements are printed.
