# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/Dominators.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/Dominators.h`
- Purpose: Clang CFG dominator/post-dominator trees plus control-dependency computation using LLVM generic dominance infrastructure.
- Important symbols:
  - Template `CFGDominatorTreeImpl<IsPostDom>`, aliases `CFGDomTree` and `CFGPostDomTree`.
  - Main APIs: `buildDominatorTree`, `dominates`, `properlyDominates`, `findNearestCommonDominator`, `changeImmediateDominator`, `isReachableFromEntry`, `dump`, `print`.
  - `ControlDependencyCalculator` built on post-dominance and `IDFCalculatorBase`.
  - LLVM specializations: `IDFCalculatorDetail::ChildrenGetterTy<clang::CFGBlock, IsPostDom>`, `GraphTraits` for `DomTreeNode*` and `CFGDomTree*`.
- Dependencies: `AnalysisDeclContext`, `CFG`, LLVM dominance, graph, and frontier utilities.
- Integration role: analysis service object (`ManagedAnalysis`) for clients needing dominance or control-dependence over Clang CFGs.
- Risks / subtle points:
  - Header documents LLVM domtree virtual-root null semantics explicitly; code assumes null CFG pointers in traversal mean virtual roots and filters them in IDF children getter.
  - `compare()` returns `true` on mismatch, not equality; easy to misread.
  - `cfg` is a raw pointer set by `buildDominatorTree`; users must not call CFG-dependent methods before initialization.
- Study notes: this is mostly thin adaptation of LLVM domtree infrastructure to Clang CFG types; the interesting custom piece is control-dependence via post-dominance frontier.
