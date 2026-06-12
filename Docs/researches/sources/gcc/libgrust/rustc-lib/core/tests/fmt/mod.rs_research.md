# Research: sources/gcc/libgrust/rustc-lib/core/tests/fmt/mod.rs

## Purpose
This module is the umbrella test entry point for formatting behavior in the `core` test suite. It wires in the specialized builder, float, and number test modules and adds targeted tests for pointer formatting, estimated capacity, residual flags, and `pad_integral`.

## Important APIs/data structures
- Submodules `builders`, `float`, and `num`.
- `format!`, `format_args!`, and `Arguments::estimated_capacity()`.
- Pointer formatting with `{:p}`.
- `core::fmt::Formatter::pad_integral`.
- Local display type `Bar`.

## Control flow
- Module declarations pull in the subordinate formatting test files.
- `test_format_flags` checks that pointer formatting does not leak flags into later formatting operations.
- `test_pointer_formats_data_pointer` verifies slices and strings format their data pointer rather than some fat-pointer representation.
- `test_estimated_capacity` compares precomputed capacity heuristics on several argument patterns.
- `pad_integral_resets` constructs a custom `Display` impl that writes before and after `pad_integral` to ensure formatter state is reset correctly.

## Dependencies
- Depends on `core::fmt` and formatting macros.
- Integrates directly with sibling test modules.

## Integration points
- Acts as the entry point for the formatting test cluster.
- The pointer tests cover formatting of references to dynamically sized types, which is a cross-cutting behavior in diagnostics and logging.
- Estimated-capacity checks protect optimization heuristics in formatting internals rather than visible semantics alone.

## Risks
- Capacity estimates are heuristic and may be intentionally adjusted, so these tests constrain optimization changes.
- Pointer formatting tests assume a specific policy for DST pointers; changing that policy would ripple across debugging output.
- `pad_integral` state-reset behavior is subtle and easy to regress in formatter internals.

## Test/build signals
- Provides direct integration coverage between formatter internals and user-facing macros.
- The presence of submodule declarations confirms this file is the local hub for the `fmt` test subset.
