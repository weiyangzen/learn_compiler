# Research: sources/linux/arch/alpha/lib/strlen.S

## Purpose
Implements the Alpha assembly routine `strlen` for the architecture string or memory library.

## Important APIs/Data Structures
- `strlen`: primary assembly symbol provided or referenced by this file.
- Local labels such as `loop`, `found`, and `done`: structure the alignment, loop, and exit subpaths inside the hand-written assembly.
- Header dependencies `linux/export.h`: provide register aliases, export macros, or ABI definitions used by the assembly.

## Control Flow
The runtime path is entirely hand-written assembly around `strlen`, with control transfer expressed by Alpha branch instructions and local labels rather than structured C constructs.

## Dependencies
- Header dependencies: `linux/export.h`.

## Integration Points
The file integrates by exporting `strlen` for generic kernel callers while still honoring Alpha-specific ABI and scheduling assumptions.

## Risks
- Hand-written assembly is tightly coupled to Alpha/ARC calling conventions, alignment behavior, and instruction scheduling; small edits can introduce subtle ABI or correctness regressions.
- The fast paths rely on local-label control flow and word-at-a-time tricks, which are efficient but difficult to reason about during review or porting.

## Test/Build Signals
- Export visibility: `strlen`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
