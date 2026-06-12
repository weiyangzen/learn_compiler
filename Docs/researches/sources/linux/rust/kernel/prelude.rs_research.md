# Research: sources/linux/rust/kernel/prelude.rs

## Purpose

This file defines the standard `kernel::prelude::*` import surface for Rust kernel code. It centralizes common core items, FFI aliases, macros, allocation types, error types, initialization traits, logging macros, and helper traits so modules can import one prelude instead of many individual symbols.

## Important APIs/Data Structures

The prelude re-exports core memory sizing/alignment functions and `Pin`; FFI integer and pointer aliases plus `CStr`; procedural and declarative macros such as `export`, `fmt`, `kunit_tests`, `module`, and `vtable`; pin-init constructs such as `PinInit`, `Init`, `Zeroable`, `pin_init`, and `pinned_drop`; allocation containers and GFP flags; error code constants, `Error`, and `Result`; logging macros; `ThisModule`; `UserPtr`; and convenience traits such as `CStrExt`.

It also re-exports `dbg` with `#[doc(no_inline)]` because `std_vendor` is hidden.

## Control Flow

This file has no runtime control flow. Its behavior is compile-time name export. The comments and `#[doc(no_inline)]` annotations shape documentation and prevent some re-exports from being inlined into prelude docs.

## Dependencies

It depends on `core`, external `ffi`, `macros`, `pin_init`, and sibling kernel modules including `alloc`, `error`, `init`, `str`, and `uaccess`. Because it is a prelude, changes here affect many modules even when those modules do not explicitly name the dependency.

## Integration Points

Most Rust-for-Linux files import `prelude::*`, including several files in this work item. The prelude is the integration point for common driver authoring APIs: allocation, initialization, logging, error handling, module declaration, and C string handling.

## Risks

Adding broad re-exports can create name conflicts or make dependencies less explicit across the tree. Removing or renaming items can break many modules at once. Re-exporting macros and traits affects method resolution and documentation discoverability. Because this file has no tests of its own, regressions usually appear as widespread compile errors.

## Test/Build Signals

The primary signal is whole-crate compilation: unresolved names, ambiguous imports, or macro visibility errors reveal issues. There are no runtime tests. The example `use kernel::prelude::*;` is documentation-only.
