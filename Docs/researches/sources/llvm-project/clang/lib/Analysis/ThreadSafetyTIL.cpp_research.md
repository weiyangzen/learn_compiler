# Research: sources/llvm-project/clang/lib/Analysis/ThreadSafetyTIL.cpp

Source group: `group-004849-7157018aa67b`
Grouped report: `Docs/researches/groups/group-004849-7157018aa67b_research.md`

## `sources/llvm-project/clang/lib/Analysis/ThreadSafetyTIL.cpp`
Purpose: implements core utilities for the Thread-safety Intermediate Language: opcode printing, thunk forcing, CFG normalization, dominator/post-dominator computation, Phi simplification, and instruction numbering.

Important symbols/configuration:
- `getUnaryOpcodeString` / `getBinaryOpcodeString` map TIL enums to display strings.
- `Future::force` computes deferred expressions and updates `Status`.
- `BasicBlock::addPredecessor` / `reservePredecessors` keep predecessor lists and Phi argument arrays in sync.
- `getCanonicalVal`, `simplifyToCanonicalVal`, and `simplifyIncompleteArg` collapse trivial aliases and redundant/incomplete Phi nodes.
- `BasicBlock::topologicalSort` and `topologicalFinalSort` reorder blocks; `computeDominator` / `computePostDominator` compute tree parents.
- `SCFG::computeNormalForm` performs unreachable-block elimination, dominator/post-dominator setup, final ordering, and instruction renumbering.

Dependencies:
- Depends on the TIL class model from `ThreadSafetyTIL.h` and LLVM/Clang support types like `StringRef`.

Integration role:
- This file is the normalization/runtime support layer for the TIL structures produced by `ThreadSafetyCommon.cpp`.
- Later analyses can rely on stable block order, dominator metadata, and simplified canonical values.

Risks:
- `Future::force` has no visible guard against re-entrancy beyond status mutation.
- CFG normalization assumes no critical edges and that exit-based reverse traversal can reach all relevant blocks; those assumptions are documented in comments, not enforced here.
- Unreachable-block cleanup notes a FIXME about predecessor pointers still referencing dropped blocks.
- Phi simplification is pointer-identity based and conservative around recursion.

Study notes:
- `SCFG::computeNormalForm` is the best entrypoint for understanding block ordering invariants.
- The distinction between initial forward topological sort and final dominator-respecting reverse sort matters for later serialization and analysis passes.
- Phi simplification logic is small but central to keeping the SSA-like IR manageable.
