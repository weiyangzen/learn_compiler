# Research: sources/gcc/libgrust/rustc-lib/core/src/cmp.rs

## Purpose
This module defines Rust’s core comparison traits and utilities: `PartialEq`, `Eq`, `PartialOrd`, `Ord`, the `Ordering` enum, the `Reverse<T>` adapter, and free functions such as `min`/`max`. It is the semantic center for equality and ordering behavior across the language.

## Important APIs/Data Structures
- `PartialEq<Rhs>` defines `eq` and default `ne`.
- `Eq` is a marker extension of `PartialEq<Self>` with the hidden `assert_receiver_is_total_eq` derive hook.
- `PartialOrd<Rhs>` defines `partial_cmp` and default relational methods `lt`, `le`, `gt`, `ge`.
- `Ord` defines `cmp` and default `max`, `min`, and unstable `clamp`.
- `Ordering` has the three canonical values `Less`, `Equal`, and `Greater`, plus methods `reverse`, `then`, and `then_with`.
- `Reverse<T>` inverts the natural ordering of a wrapped value.
- Free helpers `min`, `min_by`, `min_by_key`, `max`, `max_by`, and `max_by_key` round out generic comparison operations.

## Control Flow
- Default `PartialEq::ne` is just `!self.eq(other)`.
- Default `PartialOrd` relational methods pattern-match on `partial_cmp` results using `matches!`.
- `Ordering::reverse`, `then`, and `then_with` are small branch-based combinators that allow lexicographic comparison chains to short-circuit cleanly.
- `Ord::max` and `Ord::min` forward to `max_by` and `min_by`; `clamp` asserts `min <= max` and then selects among the bounds with ordinary comparisons.
- `min_by` and `max_by` preserve deterministic tie behavior: `min_by` returns the first equal argument, `max_by` returns the second.
- Primitive comparison impls in the internal `impls` module wire built-in scalar comparisons into the trait system.

## Dependencies
- Uses `self::Ordering::*` locally and pulls in `crate::hint::unreachable_unchecked` inside primitive impl generation.
- The file also depends on compiler builtin derive macros for `PartialEq`, `Eq`, `Ord`, and `PartialOrd`.

## Integration Points
- Every collection, sorting routine, and generic algorithm in the standard library depends on these trait definitions.
- `Reverse<T>` is designed specifically for sort-key adapters like `sort_by_key`.
- `Ordering` is the currency type exchanged between `cmp`, `partial_cmp`, and higher-level comparator closures.
- Other modules in this work item, such as arrays and cells, forward their comparison behavior through these traits and types.

## Risks
- The file documents but cannot enforce algebraic laws; inconsistent manual impls across `PartialEq`, `PartialOrd`, and `Ord` will compile and then subtly break generic algorithms.
- `clamp` panics when `min > max`, so callers cannot treat it as a purely saturating primitive without validating bounds.
- Tie behavior in `min`/`max` variants is intentional and observable; changing it would be a semantic breaking change for stable APIs.
- `PartialOrd` defaults are only appropriate when `partial_cmp` is the source of truth; types with unusual comparison semantics must override carefully if needed.

## Test/Build Signals
- The core traits and `Ordering`/`Reverse` are stable, while newer helpers like `clamp` and `min_by`/`max_by` families remain unstable in this snapshot.
- The file contains extensive examples and law-oriented documentation, which is important because many correctness requirements here are semantic rather than mechanically checked.
- Builtin derive macro declarations and hidden assertion helpers show that comparison semantics are tightly integrated with compiler-generated impls.
