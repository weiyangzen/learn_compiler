# Research: sources/linux/rust/kernel/sizes.rs

## Purpose

This file exposes common kernel `SZ_*` constants to Rust. It provides both top-level `usize` constants and typed associated constants for device address-size calculations.

## Important APIs and Data Structures

The macro `define_sizes!` emits constants from `SZ_1K` through `SZ_2G` and defines the `SizeConstants` trait. The trait is implemented for `u32`, `u64`, and `usize`, giving callers expressions such as `u64::SZ_1M`.

## Control Flow

At compile time, `define_sizes!` expands into top-level constants sourced from `bindings::SZ_*`, a trait declaration, and repetitive trait implementations. Each associated constant asserts that the source constant fits in the target integer type before casting.

## Dependencies

The file depends on generated `bindings` values for Linux `include/linux/sizes.h`. It has no runtime bindings calls.

## Integration Points

Drivers can use top-level constants for CPU-side memory arithmetic and `SizeConstants` for hardware address spaces where `usize` is not the right width. This avoids repeated ad hoc casts in MMIO, DMA, or firmware-size code.

## Risks

The implementation assumes all emitted `SZ_*` values fit in `u32`, which is true for the current range through `SZ_2G`. Any future larger constant added to the macro would need revisiting for the `u32` implementation.

## Test and Build Signals

The documentation examples cover `PAGE_SIZE`, top-level constants, and typed constants. Compile-time assertions inside associated constants are the main build signal for width safety.
