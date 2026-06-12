# Research: sources/linux/rust/kernel/num.rs

## Purpose
This file collects numeric helpers for the Rust kernel crate. In this snapshot it re-exports bounded-number support and defines a common trait for primitive integer types.

## Important APIs/data structures
`Unsigned` and `Signed` are marker enums used as associated-type values. `Integer` is a trait describing primitive integer capabilities: copy/clone, ordering, arithmetic assignment, bitwise operations, shifts by `u32`, `Not`, associated `Signedness`, and a `BITS` constant. The `impl_integer!` macro implements `Integer` for all standard signed and unsigned primitive integer types, including pointer-sized integers.

## Control flow
There is no runtime control flow. The file is a compile-time trait and module definition layer. `pub mod bounded; pub use bounded::*;` exposes the sibling bounded-number module to users of `kernel::num`.

## Dependencies
The file depends on `core::ops` traits and the sibling `num/bounded.rs` module. It is exposed by `lib.rs` as `pub mod num`.

## Integration points
Generic kernel Rust code can bound integer type parameters with `Integer` when it needs primitive arithmetic and bitwise behavior plus signedness metadata. Bounded integer types are integrated by re-export so callers can use `kernel::num::*`.

## Risks
`Integer` is intentionally broad and only implemented for primitive integers in this file. Generic code using it still needs to handle overflow behavior explicitly; the trait does not imply checked arithmetic or kernel-specific range guarantees.

## Test/build signals
There are no local tests. Build signals are successful trait implementation for all primitive integer types and successful compilation of the `bounded` module re-export.
