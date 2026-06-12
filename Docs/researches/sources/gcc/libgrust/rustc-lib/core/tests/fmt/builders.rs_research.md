# Research: sources/gcc/libgrust/rustc-lib/core/tests/fmt/builders.rs

## Purpose
This file exercises the structured debug-builder APIs in `core::fmt`, covering debug structs, tuples, maps, sets, and lists in compact and pretty modes, plus formatting-parameter forwarding and builder misuse cases.

## Important APIs/data structures
- `fmt::Formatter` builder methods: `debug_struct`, `debug_tuple`, `debug_map`, `debug_set`, `debug_list`.
- Builder methods such as `field`, `entry`, `key`, `value`, `finish`, `finish_non_exhaustive`.
- `format!`, pretty-debug formatting with `#`, and width/zero-padding forwarding through `{:03?}` / `{:#03?}`.
- Local helper debug types implementing `fmt::Debug`.

## Control flow
- Each nested module defines tiny local debug types whose `fmt` implementations exercise one builder path.
- Tests compare exact output strings for empty, single-field, multi-field, nested, and non-exhaustive cases in compact and pretty modes.
- `debug_map` additionally tests that formatting errors in keys or values propagate without internal panics.
- Three `#[should_panic]` cases confirm `debug_map` enforces its state machine: no consecutive keys, no finishing with an incomplete entry, and no value before a key.
- The final test confirms formatting flags are forwarded into contained values for all builder kinds.

## Dependencies
- Depends on `std::fmt`, `std::fmt::Write`, and `std::collections::{BTreeMap, BTreeSet}` for the forwarding test.

## Integration points
- Validates the infrastructure behind derived and manual `Debug` implementations across standard-library types.
- Builder output consistency matters for diagnostics, panic messages, and developer tooling expectations.
- Error-propagation behavior integrates with `fmt::Result` and custom formatting backends.

## Risks
- Exact whitespace and punctuation are part of the contract here; even cosmetic output changes will break tests.
- Builder misuse panics reflect internal invariants that must remain enforced to avoid malformed output or silent state corruption.
- The file is sensitive to pretty-print indentation policy changes.

## Test/build signals
- Strong golden-output coverage for all major debug builders.
- Explicit panic tests document the expected illegal builder sequences.
- Error-propagation tests guard against regressions like issue `#65231` mentioned in comments.
