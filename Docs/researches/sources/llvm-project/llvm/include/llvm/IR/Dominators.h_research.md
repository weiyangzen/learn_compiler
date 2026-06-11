# Research: sources/llvm-project/llvm/include/llvm/IR/Dominators.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Dominators.h`
Purpose: declares the dominator tree analysis API for LLVM IR basic blocks, plus associated passes, graph traits, and incremental update hooks.

Important symbols/configuration: `DominatorTree` derives from `DominatorTreeBase<BasicBlock, false>` and adds overloads for dominance over `Use`, `Value`, `Instruction`, `BasicBlockEdge`, reachability for `Use`, nearest common dominator for instructions, and graph visualization. `DomTreeBuilder` exposes templated calculate/update/verify entry points for forward and post-dominators. `DominatorTreeAnalysis`, printer/verifier passes, and `DominatorTreeWrapperPass` cover new and legacy pass managers. `VerifyDomInfo` is a global opt-in expensive checker.

Dependencies/integration: relies on CFG headers, generic dom tree support, pass managers, and update structures from `CFGUpdate`/`CFGDiff`. Many SSA correctness and transformation legality checks depend on these APIs.

Risks: unreachable-block behavior is deliberately loose; callers must handle `getNode()==nullptr` and not assume stable presence of unreachable blocks. Incremental updates are supported, but stale block numbering/CFG assumptions can invalidate dependent analyses.

Study notes: the specialized dominance queries over `Use` and `Instruction` matter more than basic block dominance in SSA transforms, especially around invokes, self-uses, and edge dominance.
