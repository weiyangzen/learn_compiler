# Research: sources/llvm-project/llvm/lib/IR/Dominators.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/Dominators.cpp`
- Purpose: instantiates dominator/post-dominator templates, implements `DominatorTree` query helpers, and provides new/legacy pass-manager wrappers.
- Important symbols: template instantiations for `DomTreeNodeBase`, `DominatorTreeBase`, `DomTreeBuilder` operations; `VerifyDomInfo` CLI flag; `DominatorTree::dominates(...)` overloads handle instructions, uses, blocks, and critical-edge cases.
- Dependencies/integration: depends on CFG utilities, instruction classes like `PHINode`, `InvokeInst`, `CallBrInst`, generic dominator construction support, and pass-manager APIs.
- Risks: dominance queries have many special cases for unreachable code, PHI edge uses, invoke normal destinations, and duplicate edges; mistakes here would silently break verifier and many analyses.
- Study notes: the most valuable routines to study are the `dominates` overload set and `findNearestCommonDominator`; wrapper passes are thin and mainly expose recalculation/printing/verification.
