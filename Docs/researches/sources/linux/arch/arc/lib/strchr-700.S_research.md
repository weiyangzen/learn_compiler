# Research: sources/linux/arch/arc/lib/strchr-700.S

## Purpose
Implements an ARC700-optimized `strchr()` that scans mostly word-at-a-time and uses branch-minimizing zero/character detection.

## Important APIs/Data Structures
- Exports `strchr`.
- Uses replicated-byte masks and `norm`-based first-match extraction instead of frequent unpredictable branches.

## Control Flow
- Normalizes the search byte, handles initial misalignment, and primes an aligned word loop.
- Each iteration checks both for zero bytes and for bytes equal to the target.
- On a match, it computes the exact byte position within the loaded word and returns the pointer.
- On detecting a string terminator before the target, it returns `NULL`.

## Dependencies
- Tuned for ARC700 pipeline characteristics and endianness-specific bit handling.

## Integration Points
- Built unconditionally by the ARC lib Makefile.
- Used by generic kernel string-search call sites.

## Risks
- Zero-detection and target-detection masks differ between endian modes and are nontrivial.
- Alignment-sensitive layout comments indicate some performance depends on code placement as well as logic.

## Test/Build Signals
- Runtime coverage should include target-at-start, target-late, target-absent, and strings beginning unaligned.
- Build signal is correct assembly for both endianness modes.
