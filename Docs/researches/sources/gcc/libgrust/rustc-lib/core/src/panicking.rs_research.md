# Research: sources/gcc/libgrust/rustc-lib/core/src/panicking.rs

## Purpose
`panicking.rs` is `libcore`’s bridge from panic sites to the crate-provided panic handler. It declares the minimal lang items and helper functions the compiler and `panic!` macro expansion need, while keeping actual panic implementation external because `libcore` cannot own allocation or process-wide panic policy.

## Important APIs/data structures
- `#[lang = "panic"] pub fn panic(expr: &'static str) -> !` handles non-format panic strings and MIR-generated assert/overflow panics.
- `pub fn panic_str(expr: &str) -> !` is the const-evaluation oriented string panic path (`panic_str` lang item outside bootstrap).
- `#[lang = "panic_bounds_check"] fn panic_bounds_check(index, len) -> !` is compiler-wired for bounds-check failures.
- `pub fn panic_fmt(fmt: fmt::Arguments<'_>) -> !` is the formatting-based common funnel.
- Uses `PanicInfo` and `Location` from `crate::panic`.

## Control flow
- All public panic entry points immediately check `cfg!(feature = "panic_immediate_abort")`; if enabled, they abort instead of constructing metadata.
- `panic(expr)` avoids `format_args!` and calls `fmt::Arguments::new_v1(&[expr], &[])` to reduce binary size.
- `panic_str(expr)` forwards to `panic_fmt(format_args!("{}", expr))`.
- `panic_bounds_check` formats a specific out-of-bounds message and then also funnels into `panic!`/`panic_fmt`.
- `panic_fmt` constructs `PanicInfo::internal_constructor(Some(&fmt), Location::caller())`, declares the external `#[lang = "panic_impl"]` symbol, and then calls it through `unsafe`.

## Dependencies
- Uses `crate::fmt` for `fmt::Arguments`.
- Uses `crate::panic::{Location, PanicInfo}` for metadata packaging.
- Uses `super::intrinsics::abort()` under `panic_immediate_abort`.
- Relies on compiler-recognized lang items: `panic`, `panic_str`, `panic_bounds_check`, and `panic_impl`.

## Integration points
- This file is the direct dependency target for `panic!` expansion in `core` and for compiler-emitted panic paths such as bounds checks.
- The external `panic_impl` symbol must be supplied by an upstream crate through `#[panic_handler]`; without that, `libcore`’s panic declarations are incomplete.
- `Location::caller()` means wrappers marked `#[track_caller]` preserve user callsites into the final panic metadata.

## Risks
- Behavior changes materially under `panic_immediate_abort`; callers expecting unwind-like handler behavior will not get it.
- The `panic_impl` call is `unsafe` and external. A mismatched or incorrect upstream panic handler breaks the whole panic path.
- Size-optimization choices in `panic(expr)` are deliberate. Seemingly cosmetic refactors here can regress code size across all panic-capable binaries.
- Because `libcore` cannot allocate, payload richness is limited compared with `std` panic flows.

## Test/build signals
- The module comment explicitly documents the required upstream `panic_impl` signature.
- Lang-item annotations are the strongest build signal: these functions are compiler integration points rather than ordinary helpers.
- There are no inline tests or rustdoc examples here; validation is primarily by successful compiler/runtime linkage and panic-path behavior in broader library tests.
