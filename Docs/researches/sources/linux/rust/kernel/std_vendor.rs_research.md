# Research: sources/linux/rust/kernel/std_vendor.rs

## Purpose

This file vendors the standard Rust `dbg!` macro behavior for kernel use. It adapts debug printing to the kernel log instead of stderr while preserving ownership and return-value semantics.

## Important APIs and Data Structures

The exported `dbg!` macro supports zero arguments, one expression, and multiple expressions. Single-expression calls print source file, line, column, expression text, and pretty `Debug` output; multiple-expression calls return a tuple of evaluated values.

## Control Flow

The zero-argument arm prints only source location. The expression arm uses `match $val { tmp => ...; tmp }` so temporaries live long enough for formatting and the original value is returned after printing. The variadic arm recursively invokes `dbg!` for each expression.

## Dependencies

The macro depends on `pr_info!`, `core::file!`, `core::line!`, `core::column!`, and `core::stringify!`. It also requires the printed value to implement `Debug` when an expression is supplied.

## Integration Points

Kernel Rust developers can use `dbg!` temporarily during development in places where `pr_info!` output is acceptable. It is not intended as stable logging infrastructure; committed diagnostics should use normal printk-style macros.

## Risks

Like standard `dbg!`, the macro moves non-`Copy` values unless callers pass references. It logs in release builds too, so accidental committed uses can create noisy kernel logs or expose sensitive state.

## Test and Build Signals

The file contains extensive documentation examples inherited from standard behavior. Build validation is macro expansion plus availability of `pr_info!` and `Debug` implementations at call sites.
