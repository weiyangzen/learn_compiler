# Research: sources/gcc/libgrust/rustc-lib/core/tests/intrinsics.rs

## Purpose
This file is a compact regression suite for a few core intrinsics-facing APIs. It checks `TypeId` stability across sized and unsized types, and confirms that `core::intrinsics::assume` is permitted inside const contexts when the corresponding feature gate is enabled.

## Important APIs and Data Structures
The file uses `core::any::TypeId` and `core::intrinsics::assume`. The local marker types `X`, `Y`, and trait `Z` are only scaffolding for `TypeId::of::<T>()` comparisons.

## Control Flow
The first two tests compare `TypeId` values for identical and different types, once with normal structs and once with DST-style definitions (`str` and `dyn Z`). The final test defines an `unsafe const fn foo`, calls `assume(y != 0)`, performs division, and checks the const-call result at runtime.

## Dependencies
Dependencies are limited to the `core` crate plus the `const_assume` and `core_intrinsics` feature gates enabled by the crate root.

## Integration Points
`lib.rs` registers this file as `mod intrinsics;`. The file is self-contained and does not share helpers with other listed test modules.

## Risks
The `assume` test is intentionally narrow: it proves const-context availability, not semantic correctness if the assumption is violated. The `TypeId` tests also only cover equality and inequality properties, not layout or cross-crate stability.

## Test/Build Signals
All signals are direct `#[test]` assertions. Build success depends on unstable intrinsic feature gates remaining enabled in the test crate root.
