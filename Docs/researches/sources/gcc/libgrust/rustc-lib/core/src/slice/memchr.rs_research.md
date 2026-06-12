# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/memchr.rs

## Purpose
This file implements fast byte search primitives `memchr` and `memrchr` for slices. It provides low-level forward and reverse single-byte scanning optimized with word-at-a-time techniques and used by other slice code such as specialized containment checks.

## Important APIs/data structures
- Constants:
  - `LO_U64`, `HI_U64`
  - truncated `LO_USIZE`, `HI_USIZE`
  - `USIZE_BYTES`
- Internal helpers:
  - `contains_zero_byte(x: usize) -> bool`
  - `repeat_byte(b: u8) -> usize` with target-pointer-width-specific implementations
- Public functions:
  - `pub fn memchr(x: u8, text: &[u8]) -> Option<usize>`
  - `pub fn memrchr(x: u8, text: &[u8]) -> Option<usize>`
- Internal forward-search worker:
  - `memchr_general_case`

## Control flow
- `memchr` chooses a small-slice fast path using `iter().position` for inputs shorter than two machine words; otherwise it enters `memchr_general_case`.
- `memchr_general_case` divides the slice into:
  - an initial unaligned prefix
  - a body scanned two `usize` words at a time
  - a tail searched scalarly after the loop stops
- The word scan XORs each loaded word with a repeated target byte and uses `contains_zero_byte` to detect candidate matches without checking each byte individually.
- `memrchr` mirrors the same idea from the end:
  - scalar search of the unaligned suffix
  - reverse two-word scanning over aligned middle chunks
  - scalar `rposition` over the remaining prefix

## Dependencies
- Uses `crate::cmp` for offset clamping.
- Uses `crate::mem` for machine word size and `align_to`.
- Depends on raw pointer arithmetic and aligned/unaligned word loads.

## Integration points
- Used by `slice/cmp.rs` to accelerate `u8` and `i8` containment checks.
- Serves as a foundational byte-search primitive that can be reused by other slice/string logic without depending on external libc search routines.
- The implementation originates from `rust-memchr`, so it brings a proven standalone algorithm into `core`.

## Risks
- Unsafe aligned word loads depend on correct alignment-offset calculations and loop bounds.
- Pointer-width-specific behavior is intentionally tuned; portability bugs would surface on less common targets.
- The algorithm only narrows to "possible match" at the word stage and still relies on a scalar confirmation pass from the break point onward; incorrect loop termination would cause false negatives.

## Test/build signals
- The file header documents provenance from `rust-memchr`, which is a positive maintenance signal.
- Public API surface is small but performance-sensitive, so coverage likely includes correctness tests over edge cases and codegen/perf regression monitoring in dependent slice APIs.
- No inline tests appear in the file itself.
