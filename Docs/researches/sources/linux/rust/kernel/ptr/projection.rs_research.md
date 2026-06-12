# Research: sources/linux/rust/kernel/ptr/projection.rs

## Purpose

This file implements the machinery behind `kernel::ptr::project!`, a macro for projecting raw pointers through fields and array/slice indices while preserving provenance and supporting both compile-time and runtime bounds checking.

## Important APIs/Data Structures

`OutOfBound` converts to `ERANGE` for fallible projections. `ProjectIndex<T>` is an unsafe trait similar to `SliceIndex` but for raw pointers; implementations cover arrays via slice forwarding, single `usize` indices, ranges, range-to, range-from, and full ranges. `ProjectField<const DEREF: bool>` computes field projections while deliberately creating ambiguity for types implementing `Deref`.

`project_pointer!` is the exported macro. It accepts const or mutable raw pointers and projection chains like `.field`, `[index]`, and `[index]?`.

## Control Flow

Field projection uses a `MaybeUninit` allocation to compute the byte offset of a field with a valid temporary base, then applies that offset to the caller's possibly non-dereferenceable raw pointer with `wrapping_byte_offset`. The macro includes a dead-code field reference to catch unaligned-field cases.

Index projection either calls `ProjectIndex::index`, which build-errors if the compiler cannot prove the index is in bounds, or `ProjectIndex::get`, which returns `OutOfBound` through `?` on runtime failure. Macro recursion applies each projection step to the current pointer and returns the final pointer with the requested mutability.

## Dependencies

The file depends on `MaybeUninit`, `Deref`, the kernel prelude for `Error`, `Result`, `ERANGE`, and macros `build_error!`. It also uses slice pointer metadata and raw pointer offset APIs from core.

## Integration Points

The public integration point is `kernel::ptr::project!`, re-exported by `ptr.rs` as `ptr::project`. It is useful for I/O pointers, DMA descriptors, packed-ish register blocks where raw pointer projection is needed, and any code that cannot form normal Rust references.

## Risks

The unsafe trait contracts are critical: implementors must preserve provenance and keep returned pointers within the input allocation range. The field projection guard rejects `Deref` bases by ambiguity, because implicit deref could project through a different allocation. Runtime `[index]?` requires the surrounding function or closure to return a compatible `Result`. The macro uses mutable raw pointers internally even for const projection, then casts back.

## Test/Build Signals

Rustdoc examples cover field projection, tuple fields, build-time checked indexing, fallible indexing, and mutable projection. Invalid compile-time indexes intentionally trigger `build_error!`; fallible out-of-range indexes produce `ERANGE`. No local KUnit tests appear.
