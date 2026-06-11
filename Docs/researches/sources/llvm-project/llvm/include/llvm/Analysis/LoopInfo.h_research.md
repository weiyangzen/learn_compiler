# Research: sources/llvm-project/llvm/include/llvm/Analysis/LoopInfo.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopInfo.h`
- Purpose: LLVM IR specialization of natural loop analysis plus rich loop-query/manipulation helpers and metadata utilities.
- Important symbols: `Loop` with invariance/hoisting helpers, induction/bounds APIs, guard/canonical/LCSSA/simplify/parallel checks, loop metadata mutation helpers, debug-location helpers; `LoopInfo`; `LoopAnalysis`, printer/verifier passes, legacy `LoopInfoWrapperPass`; many loop metadata helper functions.
- Dependencies: dominator tree, scalar evolution, MemorySSAUpdater, IR instructions/metadata, generic loop info templates, old/new PM.
- Integration role: one of the core function analyses used almost everywhere in loop transforms and legality checks.
- Risks: many helpers assume valid loop states such as simplify form, rotated form, or LCSSA. Mutation helpers like `erase` update the forest without immediately deleting loop objects, so lifetime/cached-pointer issues matter.
- Study notes: this header is broad. High-value areas are `LoopBounds`, LCSSA-preservation checks, and loop metadata helpers for transformation control.
