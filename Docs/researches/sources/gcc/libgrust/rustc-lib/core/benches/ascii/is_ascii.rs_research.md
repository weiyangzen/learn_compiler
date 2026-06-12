# Research: sources/gcc/libgrust/rustc-lib/core/benches/ascii/is_ascii.rs

## Purpose
Focused benchmark file for `is_ascii`-style checks, including alignment-sensitive alternative implementations.

## Important APIs/Data Structures
Defines macro-generated benchmark modules, helper functions `is_ascii_align_to`, `is_ascii_align_to_unrolled`, and `contains_nonascii`.

## Control Flow
Each bench slices one of several aligned or intentionally unaligned byte ranges, then compares libcore’s implementation against iterator-based and word-at-a-time alternatives.

## Dependencies
Depends on `LONG`, `MEDIUM`, and `SHORT` from the parent module, `test::Bencher`, and `core::mem::size_of::<usize>()`.

## Integration Points
Integrates into the ASCII benchmark suite to test whether alignment-aware word scanning outperforms the baseline implementation across realistic slice offsets.

## Risks
The word-at-a-time helpers rely on unsafe `align_to` calls and are benchmark-only experiments; they are good for comparison but risky to reuse blindly as production code.

## Test/Build Signals
Build signals are the `#[bench]` harness and explicit unaligned cases that act as a form of behavioral stress coverage.
