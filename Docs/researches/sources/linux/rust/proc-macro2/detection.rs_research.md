# Research: sources/linux/rust/proc-macro2/detection.rs

## Purpose
This file detects whether the compiler's `proc_macro` API is available in the current context. `proc-macro2` uses the result to choose compiler-backed or fallback implementations.

## Important APIs/Data Structures
`WORKS: AtomicUsize` stores unknown/false/true as 0/1/2. `INIT: Once` ensures detection runs once. Public crate-internal functions are `inside_proc_macro`, `force_fallback`, and `unforce_fallback`.

## Control Flow
`inside_proc_macro` checks the cached state, runs `initialize` once if unknown, then recurses into the cached fast path. `force_fallback` stores false. `unforce_fallback` reruns initialization. With `proc_macro::is_available`, initialization directly queries the compiler API. Without that API, it temporarily installs a null panic hook and uses `catch_unwind(proc_macro::Span::call_site)` to infer availability, then restores the hook and checks for races.

## Dependencies
It depends on atomics, `std::sync::Once`, `proc_macro`, and conditionally `std::panic`.

## Integration Points
The fallback module's `force` and `unforce` functions call this detection layer. Higher-level `proc-macro2` wrappers choose implementation variants based on `inside_proc_macro`.

## Risks
The no-`is_available` path has a documented panic-hook race with other threads. `force_fallback` globally changes behavior. Detection must not print panic noise during normal non-proc-macro use.

## Test/Build Signals
Tests should cover use inside and outside procedural macros, forced fallback, unforce behavior, and legacy compilers without `proc_macro::is_available`.
