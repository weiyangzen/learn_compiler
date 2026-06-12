# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/bignum.rs

## Purpose
This file is a focused arithmetic regression suite for the private big-integer helper used by core numeric formatting and parsing internals. It validates normal arithmetic, panic-on-overflow behavior, bit inspection, comparison, and debug formatting.

## Important APIs and Data Structures
The central type is `core::num::bignum::tests::Big8x3` imported as `Big`. The suite uses constructors like `from_small` and `from_u64`, plus methods `add`, `add_small`, `sub`, `mul_small`, `mul_pow2`, `mul_pow5`, `mul_digits`, `div_rem_small`, `div_rem`, `is_zero`, `get_bit`, `bit_length`, and derived ordering / formatting.

## Control Flow
Most tests are small table-driven assertions over specific input/output pairs. Overflow and underflow paths are covered with `#[should_panic]` functions. Division uses a local helper to capture quotient/remainder pairs cleanly. The later tests shift from arithmetic into representation checks: `get_bit`, `bit_length`, ordering comparisons, and exact debug-format strings such as `0x12_34_56`.

## Dependencies
The file depends entirely on the private `Big8x3` test helper exposed by the core bignum module. Formatting checks use standard `format!`.

## Integration Points
`lib.rs` includes `mod num;`, and the numeric submodule pulls this file into the overall core numeric test suite. The dragon flt2dec tests use a different big-number type, but the conceptual dependency is similar: these helpers underpin float-conversion algorithms.

## Risks
Because `Big8x3` is a small fixed-capacity test type, many operations are designed to panic rather than grow dynamically. The tests therefore encode both arithmetic correctness and overflow policy. Any internal format or panic-policy change would invalidate these expectations.

## Test/Build Signals
Signals include both success assertions and `#[should_panic]` coverage. There are no benchmarks; the value here is deterministic arithmetic regression checking.
