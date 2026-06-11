# Research: sources/llvm-project/llvm/include/llvm/Analysis/InstructionSimplify.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InstructionSimplify.h`
- Purpose: large public API for folding existing IR values/instructions into simpler values without creating new instructions.
- Important symbols: per-op simplifiers (`simplifyAddInst`, `simplifyICmpInst`, `simplifyGEPInst`, etc.), generic helpers (`simplifyCmpInst`, `simplifyUnOp`, `simplifyBinOp`, `simplifyCall`, `simplifyInstruction*`), replacement utilities (`simplifyWithOpReplaced`, `replaceAndRecursivelySimplify`), and `getBestSimplifyQuery`.
- Dependencies: `SimplifyQuery` is the main context carrier; optional analyses include TLI, DT, AC, loop-standard results, FP environment, and IR classes.
- Integration role: foundational simplification layer used by many optimizations and IRBuilder folders; enables constant folding, algebraic simplification, existing-value reuse, and recursive cleanup after RAUW.
- Risks: comments explicitly warn about undef/poison resolution and def-reachability assumptions; using results without replacing all uses can expose inconsistent undef resolutions. Some simplifications are only refinements unless flags/metadata are dropped.
- Study notes: newer code should prefer `SimplifyQuery`-based APIs over deprecated explicit-argument forms; `simplifyConstrainedFPCall` has the stronger guarantee that success implies side-effect freedom.
