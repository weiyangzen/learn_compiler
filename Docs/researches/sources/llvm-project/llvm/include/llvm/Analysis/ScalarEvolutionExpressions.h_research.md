# Research: sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolutionExpressions.h

Source group: `group-006161-6a56e32f1155`
Grouped report: `Docs/researches/groups/group-006161-6a56e32f1155_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolutionExpressions.h`
- Purpose: defines the concrete SCEV expression node classes, visitors, traversals, and rewrite utilities used by `ScalarEvolution`.
- Important symbols/configuration: `SCEVTypes` enumerates all node kinds; core node classes include `SCEVConstant`, `SCEVVScale`, cast nodes (`SCEVPtrToIntExpr`, `SCEVPtrToAddrExpr`, truncate/zext/sext), n-ary nodes (`SCEVAddExpr`, `SCEVMulExpr`, min/max forms), `SCEVUDivExpr`, `SCEVAddRecExpr`, `SCEVUnknown`; helpers include `computeExpressionSize`, `SCEVVisitor`, `SCEVUseVisitor`, `SCEVTraversal`, `SCEVExprContains`, `SCEVRewriteVisitor`, `SCEVParameterRewriter`, and `SCEVLoopAddRecRewriter`.
- Dependencies: depends on `ScalarEvolution.h`, IR constants/value handles, casting support, dense containers, and LLVM error utilities.
- Integration role: this is the structural half of ScalarEvolution: node identity, operand storage, nowrap propagation, traversal, and rewriting all live here, while `ScalarEvolution.h` provides the analysis/creation API around them.
- Risks/study notes: many invariants are structural rather than enforced dynamically, e.g. addrec operands must be loop-invariant and `SCEVUnknown` relies on `CallbackVH` for RAUW/deletion tracking. `SCEVRewriteVisitor` memoization is important to avoid exponential rewrite time, and `SCEVUse`-level nowrap flags are distinct from node-level flags.
