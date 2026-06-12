# Research: sources/gcc/zlib/contrib/gcc_gvmat64/gvmat64.S

## Purpose
This file is another AMD64 assembly implementation of zlib's `longest_match()` routine, translated from Gilles Vollant's assembler and adapted for GCC-based Linux/macOS builds.

## Important APIs/Data Structures
- Exported symbols: `longest_match`, `match_init`.
- Uses Intel syntax with temporary switches back to AT&T syntax around conditional jumps.
- Hard-coded `deflate_state` field offsets: `dsWSize`, `dsWMask`, `dsWindow`, `dsPrev`, `dsMatchStart`, `dsLookahead`, `dsPrevLen`, `dsMaxChainLen`, `dsGoodMatch`, `dsNiceMatch`.
- Local spill slots: `chainlenwmask`, `nicematch`, and saved non-volatile registers.

## Control Flow
The prologue normalizes calling conventions by copying the System V arguments into the register layout expected by the body, then computes the same deflate search parameters as the C matcher. The lookup phase is split into several pre-entry loops (`LookupLoop1`, `LookupLoop2`, `LookupLoop4`) to cheaply filter candidates by comparing the trailing match word before doing the full prefix check.

If both sentinels match, the routine enters a bulk byte-comparison loop that operates on 8-byte chunks and uses mismatch-location arithmetic to recover the exact match length. Better matches update `match_start` and `best_len`; early exit happens when the nice-match threshold or chain limit is met, and the final return is capped by `lookahead`. `match_init` is a trivial return stub.

## Dependencies
- Tightly depends on `deflate_state` layout and the System V AMD64 ABI assumptions in the GCC translation.
- Uses Intel-syntax GAS support and some syntax workarounds for macOS/Xcode assemblers.
- Mirrors algorithmic expectations from zlib's `deflate.c`.

## Integration Points
- Intended as an optional performance backend for deflate's longest-match search.
- Shares the same state mutations as the C and other assembly matchers, especially `match_start`.
- Its comments explicitly position it as GCC/Linux/Mac companion code to other assembly ports.

## Risks
- The file is extremely layout-sensitive and comment-heavy because any zlib struct change can invalidate the hard-coded offsets.
- Maintaining mixed syntax (`.intel_syntax` with jump workarounds) increases portability risk across assemblers.
- Having multiple assembly implementations for the same algorithm raises long-term divergence risk from the canonical C path.

## Test/Build Signals
- Successful assembly with the documented `gcc -c -arch x86_64 gvmat64.S` style flow is the basic build signal.
- Correctness must be validated by comparing compressor outputs against the C matcher.
- Runtime value comes from benchmark improvements on AMD64 hardware.
