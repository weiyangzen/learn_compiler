# Research: sources/gcc/zlib/contrib/amd64/amd64-match.S

## Purpose
This file provides an AMD64 assembly replacement for zlib's `longest_match()` hot path in deflate, targeting faster match finding on 64-bit x86 systems.

## Important APIs/Data Structures
- Exported symbols: `longest_match`, `match_init`.
- Hard-coded accessors into `deflate_state`: `dsWSize`, `dsWMask`, `dsWindow`, `dsPrev`, `dsMatchLen`, `dsPrevMatch`, `dsStrStart`, `dsMatchStart`, `dsLookahead`, `dsPrevLen`, `dsMaxChainLen`, `dsGoodMatch`, `dsNiceMatch`.
- Internal register roles: `%rdi` carries `deflate_state*`, `%rsi` the current match, and registers like `chainlenwmask`, `windowbestlen`, `scan`, and `nicematch` hold loop state.
- Constants mirror deflate semantics: `MAX_MATCH`, `MIN_MATCH`, `MIN_LOOKAHEAD`, `MAX_MATCH_8`.

## Control Flow
The routine saves callee-saved registers, loads state fields, shortens the chain length when the previous match was already good, clamps `nice_match` to `lookahead`, and computes the search limit and scan alignment. It then walks the hash-chain candidates through `prev[cur_match & wmask]`, rejecting most candidates quickly by comparing the first and trailing two-byte sentinels.

For surviving candidates it enters an unrolled compare loop that checks data eight bytes at a time, then computes the exact mismatch byte and resulting match length. Longer matches update `match_start`, `bestlen`, and the trailing sentinel; the search exits early when `nice_match` or `MAX_MATCH` is reached, otherwise it continues until the chain budget or distance limit is exhausted. `match_init` is a no-op stub.

## Dependencies
- Coupled tightly to zlib's `deflate_state` memory layout.
- Assumes AMD64 System V calling convention unless built with the alternate offset configuration comments suggest.
- Uses specific x86-64 instructions like `prefetcht1`, `bsf`, and wide integer loads.

## Integration Points
- Intended to replace the C `longest_match()` implementation from `deflate.c` during zlib builds that select this object file.
- Updates `s->match_start` and returns the best match length expected by the deflate encoder.
- Shares algorithmic behavior with the C matcher and sibling assembly ports.

## Risks
- The implementation is brittle against `deflate_state` layout changes; the file even documents offset-regeneration snippets because mismatches would cause memory corruption.
- Platform assumptions are split between Linux and Xcode/macOS layouts via preprocessor guards, so the wrong define set can misaddress fields.
- `match_init` does nothing, so any future initialization contract added on the C side could be missed here.

## Test/Build Signals
- Successful assembly and linkage into zlib/deflate builds is the first signal.
- Behavioral validation should come from zlib compression tests comparing outputs and compression ratios against the C matcher.
- Performance-sensitive benchmarking is relevant because the file exists purely as a hot-path optimization.
