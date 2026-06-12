# Research: sources/linux/arch/alpha/lib/memchr.S

## Purpose
Implements the Alpha assembly routine `memchr` for the architecture string or memory library.

## Important APIs/Data Structures
- `memchr`: primary assembly symbol provided or referenced by this file.
- Local labels such as `$last_quad`, `$found_it`, and `$done`: structure the alignment, loop, and exit subpaths inside the hand-written assembly.
- Header dependencies `linux/export.h`: provide register aliases, export macros, or ABI definitions used by the assembly.

## Control Flow
The runtime path starts at `memchr` and then branches through local labels such as `$last_quad`, `$found_it`, `$done`, `$first_quad`, `$unrolled_loop`, and `$odd_quad_count`. Those labels split the work into alignment handling, main copy/search loops, end-of-string or end-of-count detection, and final return-value construction.

## Dependencies
- Header dependencies: `linux/export.h`.

## Integration Points
The file integrates by exporting `memchr` for generic kernel callers while still honoring Alpha-specific ABI and scheduling assumptions.

## Risks
- Hand-written assembly is tightly coupled to Alpha/ARC calling conventions, alignment behavior, and instruction scheduling; small edits can introduce subtle ABI or correctness regressions.
- The fast paths rely on local-label control flow and word-at-a-time tricks, which are efficient but difficult to reason about during review or porting.

## Test/Build Signals
- Export visibility: `memchr`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
