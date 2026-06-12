# Research: sources/linux/arch/arc/lib/strlen.S

## Purpose
Provides an optimized ARC assembly implementation of `strlen()` using multiword NUL-byte detection.

## Important APIs/Data Structures
- Exports `strlen`.
- Uses replicated-byte constants, rotated masks, and `norm`-based first-NUL position extraction.

## Control Flow
- Loads two adjacent words around the starting pointer, compensating for initial misalignment.
- Performs an early-end check for NUL in the first scanned region.
- Continues scanning in a word loop until any word contains a NUL byte, then computes the final character count from the word location and first-NUL bit position.

## Dependencies
- Depends on endian-specific bit math and ARC instructions such as `norm`.

## Integration Points
- Built unconditionally for ARC and used broadly by kernel string helpers and callers.

## Risks
- Misalignment compensation plus endian-specific termination extraction are subtle.
- Off-by-one errors would manifest as incorrect lengths or speculative reads across boundaries.

## Test/Build Signals
- Runtime tests should include empty strings, strings with early NUL, aligned/unaligned starts, and longer multiword strings.
- Build signal is assembly success for target ISA/endian combinations.
