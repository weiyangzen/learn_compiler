# Research: sources/linux/arch/alpha/lib/memmove.S

## Purpose
Implements overlap-safe memory movement on Alpha, using explicit reverse-copy loops when source and destination overlap unfavorably.

## Important APIs/Data Structures
- `memmove`: primary assembly symbol provided or referenced by this file.
- Local labels such as `$aligned_byte_loop_head_dn`, `$skip_aligned_byte_loop_head_dn`, and `$aligned_word_loop_dn`: structure the alignment, loop, and exit subpaths inside the hand-written assembly.
- Header dependencies `linux/export.h`: provide register aliases, export macros, or ABI definitions used by the assembly.

## Control Flow
The entry first decides whether a forward copy is safe; if so it falls into the normal forward strategy, and if not it switches to tail-aligned backward byte and word loops. The file keeps the reverse path simple rather than aggressively unrolled, which matches its comment about being only lightly optimized.

## Dependencies
- Header dependencies: `linux/export.h`.

## Integration Points
Exports `memmove` to generic code and relies on Alpha load/store alignment behavior plus the existing `memcpy` style conventions.

## Risks
- Hand-written assembly is tightly coupled to Alpha/ARC calling conventions, alignment behavior, and instruction scheduling; small edits can introduce subtle ABI or correctness regressions.
- The fast paths rely on local-label control flow and word-at-a-time tricks, which are efficient but difficult to reason about during review or porting.

## Test/Build Signals
- Export visibility: `memmove`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
