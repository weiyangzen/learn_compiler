# Research: sources/linux/rust/kernel/fmt.rs

## Purpose
This file defines kernel-facing formatting utilities. It re-exports selected `core::fmt` items and adds an adapter-based display trait that allows the kernel's formatting macro to format foreign types without implementing `core::fmt::Display` directly for them.

## Important APIs and Data Structures
- Re-exports: `Arguments`, `Debug`, `Error`, `Formatter`, `Result`, and `Write`.
- `pub struct Adapter<T>(pub T)` routes trait implementations inserted by the kernel `fmt!` macro.
- `impl_fmt_adapter_forward!` forwards common non-display formatting traits.
- `pub trait Display` mirrors `core::fmt::Display`.
- `impl_display_forward!` implements kernel `Display` for primitives, strings, `PanicInfo`, formatting arguments, and selected kernel smart pointers.

## Control Flow
Formatting values are wrapped in `Adapter<T>` by macros. For `Debug`, hexadecimal, binary, pointer, and exponent traits, `Adapter` simply forwards to the wrapped type's core implementation. For display, kernel code implements or uses `fmt::Display`; `Adapter<&T>` then implements `core::fmt::Display` by invoking the kernel trait.

## Dependencies
The file depends mostly on `core::fmt`. It references `crate::sync::Arc` and `crate::sync::UniqueArc` in conditional-style generic forwarding where those types already implement `core::fmt::Display`.

## Integration Points
This module underpins Rust kernel logging and formatting macros. Other modules import `crate::fmt` instead of `core::fmt` so they can implement `fmt::Debug` or return `fmt::Result` in a kernel-compatible way. `Error` and register debug implementations rely on these exports.

## Risks
The split between kernel `Display` and core `Display` can confuse authors: implementing the wrong trait may make a type unavailable to kernel formatting macros. The adapter is intentionally hidden, so direct use outside macro expansion would be fragile. Forwarding coverage must be kept in sync with expected formatting traits.

## Test/Build Signals
There are no local tests. Build signals are macro expansion success in logging/formatting users and trait-resolution success for primitive and smart-pointer display formatting.
