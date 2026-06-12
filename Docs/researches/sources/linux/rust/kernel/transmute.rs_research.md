# Research: sources/linux/rust/kernel/transmute.rs

## Purpose
This file defines marker traits for safe byte-level reinterpretation. `FromBytes` gates reading arbitrary bytes as a Rust value, and `AsBytes` gates viewing a Rust value as initialized bytes.

## Important APIs/data structures
`FromBytes` is unsafe to implement and requires every bit pattern to be valid and no interior mutability. It provides aligned reference conversion, prefix parsing, mutable conversion when paired with `AsBytes`, and unaligned copy conversion. `AsBytes` is unsafe to implement and requires all bytes of a value to be initialized, with no interior mutability. Implementations are provided for primitive integer types, ZSTs, arrays/slices where element traits hold, and for `AsBytes` additionally `bool`, `char`, and `str`.

## Control flow
`from_bytes` checks exact size and alignment before casting to `&Self`. Prefix variants split the input and delegate. Copy variants require only size and use `read_unaligned`. `as_bytes` and `as_bytes_mut` project a value's memory into byte slices using `size_of_val`.

## Dependencies
The file depends only on core memory size and pointer APIs. It is used by user-access code for typed reads and writes.

## Integration points
`uaccess.rs` uses `FromBytes` for typed reads from userspace and `AsBytes` for typed writes to userspace. Other binary parsers can use the prefix helpers to consume structured byte streams while preserving alignment and validity requirements.

## Risks
Incorrect unsafe implementations can create undefined behavior by accepting invalid bit patterns, exposing uninitialized padding, or allowing byte views of interior-mutable values. `AsBytes` also has a correctness warning against exposing kernel pointers to userspace even when doing so is not Rust UB.

## Test/build signals
Examples cover endian-sensitive `u32` parsing. Tests should exercise size mismatch, alignment mismatch, prefix splitting, unaligned copy reads, and round-trip mutable byte views for types implementing both traits.
