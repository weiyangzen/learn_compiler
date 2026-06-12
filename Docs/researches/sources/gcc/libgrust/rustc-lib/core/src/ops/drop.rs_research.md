# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/drop.rs

## Purpose
This file defines the `Drop` trait, the hook for user-defined destructors. It supplies the language contract for cleanup code run when a value goes out of scope or is otherwise destroyed.

## Important APIs/data structures
- `trait Drop` with one method: `fn drop(&mut self)`.
- Lang item `drop`, used by the compiler when generating destructor glue.
- The docs in this file encode key behavioral guarantees: field drop order, local-variable reverse drop order, and exclusivity with `Copy`.

## Control flow
- The trait itself has no implementation logic; the control flow is compiler-driven.
- At destruction time, Rust first invokes `Drop::drop` if implemented, then runs automatically generated drop glue for fields.
- The method receives `&mut self`, not ownership, which is why direct user calls are forbidden and `mem::drop` is the public explicit-drop entry point.

## Dependencies
- Compiler destructor generation and lang-item handling.
- Related runtime behaviors from `mem::drop`, panic unwinding, and `ptr::drop_in_place`, which are referenced in docs but implemented elsewhere.

## Integration points
- Re-exported by `ops/mod.rs` and used implicitly by any type implementing a destructor.
- Interacts with borrow checking, move semantics, panic unwinding, drop glue generation, and `Copy` trait restrictions.

## Risks
- Double-drop is the major soundness risk, especially in unsafe code paths using manual memory management.
- Panicking inside `drop` is dangerous during unwinding and may abort the process.
- Because drop order is part of the language contract, changes would be observable and potentially breaking.

## Test/build signals
- The file is documentation-heavy, with examples that illustrate destructor order and direct-call prohibition.
- There is no local test module; confidence instead comes from language-level enforcement and ubiquitous downstream use of destructors.
- Stable lang-item status and extensive docs signal that this is a foundational semantic contract rather than a local utility.
