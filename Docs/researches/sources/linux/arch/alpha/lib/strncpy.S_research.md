# Research: sources/linux/arch/alpha/lib/strncpy.S

## Purpose
Implements the Alpha assembly routine `strncpy` for the architecture string or memory library.

## Important APIs/Data Structures
- `strncpy`: primary assembly symbol provided or referenced by this file.
- Local labels such as `$multiword` and `$zerolen`: structure the alignment, loop, and exit subpaths inside the hand-written assembly.
- Header dependencies `linux/export.h`: provide register aliases, export macros, or ABI definitions used by the assembly.

## Control Flow
The runtime path starts at `strncpy` and then branches through local labels such as `$multiword` and `$zerolen`. Those labels split the work into alignment handling, main copy/search loops, end-of-string or end-of-count detection, and final return-value construction.

## Dependencies
- Header dependencies: `linux/export.h`.

## Integration Points
The file integrates by exporting `strncpy` for generic kernel callers while still honoring Alpha-specific ABI and scheduling assumptions.

## Risks
- Hand-written assembly is tightly coupled to Alpha/ARC calling conventions, alignment behavior, and instruction scheduling; small edits can introduce subtle ABI or correctness regressions.
- Bounded string helpers encode nuanced end-of-count and terminator semantics, so off-by-one errors or semantic drift from the documented kernel behavior are a primary maintenance risk.

## Test/Build Signals
- Export visibility: `strncpy`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
