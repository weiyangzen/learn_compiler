# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ScalarEvolutionExpander.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ScalarEvolutionExpander.h`
Purpose: declares the main IR builder for expanding SCEV expressions into executable IR, with support for canonical IV-based expansion, predicates, overflow checks, post-inc modes, reuse, hoisting, and cleanup. Important symbols include `SCEVOperand`, `PoisonFlags`, `SCEVExpander`, `SCEVInsertPointGuard`, numerous `visit*` expanders, `expandCodeFor*`, `generateOverflowCheck`, `replaceCongruentIVs`, and `SCEVExpanderCleaner`. Dependencies are broad: `ScalarEvolution`, `TargetTransformInfo`, `IRBuilder`, SCEV expression classes, dominance/loops, value handles, and command-line budget knobs. Risk/study note: poison/nowrap/exact flag handling is explicit here and easy to get wrong; the API exposes modes like `SafeUDivMode`, canonical vs literal expansion, and LCSSA preservation because expansion legality is context-sensitive.
