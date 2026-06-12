# Research: sources/gcc/zlib/contrib/asm686/match.S

## Purpose
This is a 32-bit x86 assembly implementation of zlib's `longest_match()` routine, optimized for Intel 686-class processors to accelerate deflate match searching.

## Important APIs/Data Structures
- Exported entry points: `longest_match`, `match_init`.
- Stack-frame locals cache deflate search state: `chainlenwmask`, `window`, `windowbestlen`, `scanstart`, `scanend`, `scanalign`, `nicematch`, `bestlen`, `scan`.
- Hard-coded `deflate_state` field offsets via `dsWSize`, `dsWMask`, `dsWindow`, `dsPrev`, `dsMatchStart`, `dsLookahead`, and related constants.
- Uses deflate constants `MAX_MATCH`, `MIN_LOOKAHEAD`, `MAX_MATCH_8`.

## Control Flow
The function sets up a custom stack frame, loads `deflate_state`, and derives the same search parameters as the C matcher: masked chain length, `nice_match`, candidate limit, best known length, and sentinel words from the current scan position. The main lookup loop traverses `prev[cur_match & wmask]`, quickly discarding candidates whose first or trailing words do not match.

When a candidate survives the sentinels, the routine aligns pointers and enters a tight comparison loop that checks four-byte chunks, then refines the mismatch position to byte granularity. If the resulting length beats `bestlen`, it updates `s->match_start`, recomputes the trailing sentinel, and may exit early when `nice_match` or `MAX_MATCH` is reached. On exit it caps the return value at `lookahead`. `match_init` again returns immediately.

## Dependencies
- Depends on 32-bit x86 ABI and assembler support for `.cfi` metadata.
- Hard-wired to a specific `deflate_state` layout, with `zlib1222add` compensating for historical struct growth.
- Uses zlib deflate semantics from `deflate.c`.

## Integration Points
- Serves as an interchangeable backend for the encoder's longest-match search.
- Writes `dsMatchStart` in the shared deflate state and returns the chosen match length to the caller.
- Must remain behaviorally identical to the C implementation for output compatibility.

## Risks
- Offset maintenance is manual and version-sensitive; future zlib structure changes can silently invalidate the assembly.
- The file contains historical compatibility notes for zlib 1.0.4 through 1.2.2.2+, which signals fragile long-term maintenance.
- CPU-specific tuning may underperform or misbehave on non-686-compatible targets even if assembly still builds.

## Test/Build Signals
- Assembler success on 32-bit toolchains and clean linkage into zlib are required build signals.
- Regression coverage should compare compressed outputs against the C implementation.
- Compression speed benchmarks on representative corpora are the practical reason to keep this file active.
