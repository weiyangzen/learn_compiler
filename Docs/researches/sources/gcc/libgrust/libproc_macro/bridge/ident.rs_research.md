# Research: sources/gcc/libgrust/libproc_macro/bridge/ident.rs

## Purpose
Rust bridge representation of identifiers that delegates storage and cloning to the C++ bridge library.

## Important APIs/Data Structures
Defines `Ident` with `is_raw`, `value`, and `span`, plus extern constructors and lifetime operations `Ident__new`, `Ident__new_raw`, `Ident__drop`, and `Ident__clone`.

## Control Flow
Creation calls into C++, span getters and setters operate locally on the mirrored struct, display prepends `r#` when needed, and `Drop` hands deallocation back to the runtime.

## Dependencies
Depends on `FFIString`, `Span`, the C ABI symbols from `libproc_macro_internal`, and standard formatting.

## Integration Points
Integrates with both the public `proc_macro::Ident` wrapper and the token-stream bridge enum that stores identifiers by value.

## Risks
The Rust side assumes the C++ constructor validates identifier syntax; if that contract weakens, invalid identifiers could be created with no local checks.

## Test/Build Signals
Build signals are the explicit extern ABI and trait impls; no parser or constructor tests live in this file.
