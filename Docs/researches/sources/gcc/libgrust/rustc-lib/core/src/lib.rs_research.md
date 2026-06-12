# Research: sources/gcc/libgrust/rustc-lib/core/src/lib.rs

## Purpose

This is the crate root for `libcore`. It declares the crate-level compilation model, feature gates, lint policy, module tree, macro imports, and top-level re-exports that define the dependency-free Rust core library.

## Important APIs/Data Structures

- Crate-level attributes:
  - `#![no_core]`
  - `#![cfg(not(test))]`
  - many `#![feature(...)]`, lint settings, and doc settings
  - `#![deny(unsafe_op_in_unsafe_fn)]`
- Prelude import:
  - `#[prelude_import] use prelude::v1::*;`
- Macro and internal support modules:
  - `mod macros`, `mod internal_macros`, `mod int_macros`
- Public module exports include:
  - foundational modules such as `mem`, `ptr`, `cmp`, `ops`, `iter`, `option`, `result`, `fmt`, `slice`, `str`
  - unstable `pub mod lazy`
  - async support modules `future`, `task`
  - allocator trait module `alloc`
  - primitive shells and `num`
- Architecture integration:
  - pulls in `core_arch` from an external path and re-exports `arch`

## Control Flow

Runtime control flow is minimal because this is a crate root, but compile-time control flow is dense:

- The crate disables itself under `test` to avoid duplicate lang items when linked with `libtest`.
- Feature gates and lint directives configure the compilation environment required by core language items.
- `#[macro_use]` imports front-load macros before the rest of the module tree.
- Path attributes redirect numeric and architecture modules to nonstandard source locations.
- The module list establishes the public API surface and the internal compilation order for the crate.

## Dependencies

- Compiler-provided lang items and feature machinery
- External symbol expectations documented in the crate docs: `memcpy`, `memcmp`, `memset`, `rust_begin_panic`, `rust_eh_personality`
- External `core_arch` source tree via `#[path = "../../stdarch/crates/core_arch/src/mod.rs"]`
- Internal modules throughout `core/src`

## Integration Points

- Exposes `iter`, `lazy`, and `macros` from this work item into the crate-wide public API.
- Serves as the root integration point between compiler lowering, platform intrinsics, architecture modules, and the pure-Rust core modules.
- The doc comments explain the contract expected from consumers embedding `libcore` in freestanding or compiler-runtime environments.

## Risks

- Because this file defines crate-wide features and lang-item context, mistakes here can break large parts of the build rather than a single module.
- `#![no_core]` plus extensive feature gating means the crate is tightly coupled to compiler internals and bootstrap state.
- The explicit `cfg(not(test))` workaround signals fragile interactions with lang items and test harness linkage.
- External path imports like `core_arch` create cross-repository coupling.

## Test/Build Signals

- The file is dominated by crate attributes, feature gates, and module declarations, which is the strongest possible build-configuration signal.
- The introductory crate docs enumerate required external symbols, clarifying link-time expectations.
- `cfg(test)` handling and bootstrap-conditioned features indicate that successful builds depend on compiler mode and test mode, not just source correctness.

