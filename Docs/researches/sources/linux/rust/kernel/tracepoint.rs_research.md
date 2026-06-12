# Research: sources/linux/rust/kernel/tracepoint.rs

## Purpose
This file defines a macro for declaring Rust entry points to kernel tracepoints. It gives Rust code a conditional wrapper that checks whether a tracepoint is enabled before calling the generated C trace function.

## Important APIs/data structures
`declare_trace!` accepts one or more unsafe function declarations and emits corresponding unsafe Rust functions. The generated function uses `static_branch_unlikely!` against `__tracepoint_<name>` when `CONFIG_TRACEPOINTS` is enabled and calls `rust_do_trace_<name>` only when tracing is active.

## Control flow
For each declared tracepoint, the generated function checks the tracepoint static key. If enabled, it invokes the C-side `rust_do_trace_*` binding with the provided arguments. If tracepoints are disabled at compile time, it only binds each argument to `_unused` to avoid warnings.

## Dependencies
The macro depends on `macros::paste!`, `jump_label::static_branch_unlikely!`, generated tracepoint bindings, and `CONFIG_TRACEPOINTS`.

## Integration points
Rust subsystems can use this macro to declare tracepoint wrappers whose safety requirements match the underlying C tracepoint. The macro exports through `pub use declare_trace`.

## Risks
Generated functions are unsafe because only the caller can satisfy the C tracepoint's argument validity and context requirements. Missing or mismatched generated C bindings will cause build failures. Disabled tracepoints intentionally do nothing, so side effects must not be hidden in argument evaluation assumptions beyond normal function-call evaluation.

## Test/build signals
Build should be tested with `CONFIG_TRACEPOINTS` both enabled and disabled. Enabled builds require `__tracepoint_*` and `rust_do_trace_*` symbols for each declared tracepoint.
