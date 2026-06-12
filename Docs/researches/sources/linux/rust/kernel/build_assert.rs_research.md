# Research: sources/linux/rust/kernel/build_assert.rs

## Purpose

This file defines and documents Rust build-time assertion macros used throughout the kernel crate. It covers static assertions, const-context assertions, and optimizer-backed build assertions.

## Important APIs/data structures

- Re-exports `static_assert!`, `const_assert!`, `build_error!`, and `build_assert!`.
- `static_assert!(condition[, message])` emits a `const` assertion and can be used outside bodies.
- `const_assert!(condition[, message])` emits a const block assertion suitable for generics inside bodies.
- `build_error!([message])` calls the hidden `build_assert::build_error` function.
- `build_assert!(condition[, message])` triggers `build_error!` if a condition cannot be proven true.

## Control flow

`static_assert!` expands to `const _: () = core::assert!(...)`. `const_assert!` expands to `const { core::assert!(...) }`. `build_assert!` emits an ordinary `if !$cond` branch that calls `build_error`; when inlined and optimized, valid call sites erase the failure branch, while invalid or unproven call sites produce const panic or build/link errors.

## Dependencies

The file depends on the crate-level `build_error` module/function and Rust core assertion behavior. Other files in this work item use these macros in bit helpers, vtable defaults, name-length checking, and static validation.

## Integration points

`bits.rs` uses `build_assert!` in const bit/mask helpers. `cpufreq.rs` uses it to ensure driver names fit `CPUFREQ_NAME_LEN`. `configfs.rs` and `cpufreq.rs` use `build_error!` for unimplemented optional vtable methods.

## Risks

`build_assert!` depends on optimization and inlining when conditions involve runtime-looking values; missing `#[inline(always)]` can turn a valid intended use into a build failure. `const_assert!` inside unused generic functions may not be instantiated, so it is weaker than `static_assert!` for non-generic facts.

## Test/build signals

The file is documentation-heavy with examples for each macro, but has no local tests. The primary signal is compile-time behavior of modules that use the macros.
