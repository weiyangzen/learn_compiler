# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/mod.rs

## Purpose
This file is the root of `core::ops`. It documents Rust’s overloadable operator model, declares the `ops` submodules, and re-exports the public traits and range/control-flow types that make up the module surface.

## Important APIs/data structures
- Submodule declarations:
  - `arith`, `bit`, `control_flow`, `deref`, `drop`, `function`, `generator`, `index`, `range`, `try`, `unsize`
- Public re-exports:
  - arithmetic and assignment traits
  - bitwise and shift traits
  - `Deref`, `DerefMut`, `Receiver`
  - `Drop`
  - `Fn`, `FnMut`, `FnOnce`
  - `Index`, `IndexMut`
  - `Range*`, `Bound`, `RangeBounds`
  - unstable `Try`, `Generator`, `GeneratorState`, `CoerceUnsized`, `DispatchFromDyn`, `ControlFlow`

## Control flow
- There is almost no runtime behavior; the file’s logic is organizational.
- The main sequence is: explain operator overloading semantics in docs, declare submodules, then selectively re-export stabilized and unstable items with their feature gates.

## Dependencies
- Depends on all sibling `ops/*` modules.
- Stability and feature-gate attributes determine what consumers can access on stable vs nightly builds.

## Integration points
- This is the public import surface for `core::ops` and therefore the entry point used by the prelude and by explicit `use core::ops::...` statements.
- The docs here frame how users should interpret operator trait design and what is or is not overloadable.

## Risks
- Incorrect re-exports or feature annotations would make traits disappear, become incorrectly stable, or diverge from upstream Rust expectations.
- Because this module aggregates compiler-facing lang-item traits, surface drift here has outsized downstream impact.

## Test/build signals
- The file has extensive module-level documentation with representative examples for arithmetic and callable traits.
- There are no inline tests, but breakage here would quickly surface as compilation failures in any code importing operator traits from `core::ops`.
- Stability annotations on re-exports are a key maintenance signal because they must match the underlying items.
