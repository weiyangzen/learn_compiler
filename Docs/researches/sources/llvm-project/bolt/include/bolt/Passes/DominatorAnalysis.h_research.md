# Research: sources/llvm-project/bolt/include/bolt/Passes/DominatorAnalysis.h

## Purpose
Implements instruction-level dominator and post-dominator analysis on top of the generic dataflow engine. Instruction-level precision is used because invoke instructions can create mid-block exceptional exits that basic-block dominance cannot represent accurately.

## Important APIs/Data Structures
`DominatorAnalysis<Backward>` derives from `InstrsDataflowAnalysis` with a `BitVector` universe of instructions. Public APIs include `doesADominateB`, `doForAllDominators`, `getDominanceFrontierFor`, and `run()`. The template parameter selects forward dominance or backward post-dominance.

## Control Flow
`preflight()` indexes every instruction. Entry blocks start empty for forward analysis, exit blocks start empty for backward analysis, and other points start with the full universe. Confluence is set intersection, and `computeNext()` gens the current non-CFI instruction.

## Dependencies
Depends on `DataflowAnalysis.h`, BOLT CFG and instruction annotations, `BitVector`, and `MCPlusBuilder` instruction classification. It also references the `opts::TimeOpts` command-line option for timing instrumentation in concrete implementation paths.

## Integration Points
Used by passes that need dominance frontier or reachability guarantees, including shrink wrapping and profile-count equalization in `MCF.h`. Results are cached through `DataflowInfoManager` as both dominators and post-dominators.

## Risks
The dominance frontier helper asserts that post-dominator frontier is not implemented. Empty-block handling approximates BB dominance by walking successors, which assumes simple empty-block chains. Stale instruction indexing after mutation requires manager invalidation.

## Test/Build Signals
Correctness signals are expected dominance answers around invokes, entry, and exit blocks; no assertion from empty blocks or unsupported post-frontier calls; and profile/layout passes making stable decisions when dominance is queried repeatedly.
