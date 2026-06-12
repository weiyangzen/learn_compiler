# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NoRecursionCheck.cpp

## Purpose
Implements a check that finds recursive call chains by building a call graph and reporting strongly connected components with cycles.

## Important APIs/Data Structures
Uses `clang::CallGraph`, `CallGraphNode::CallRecord`, `llvm::scc_iterator`, `SmallSetVector`, and `SmallVector`. `pathfindSomeCycle` finds one representative cyclic call stack inside an SCC.

## Control Flow
`registerMatchers` binds the translation unit. `check` builds a call graph from the TU and iterates SCCs; cyclic SCCs are passed to `handleSCC`. `handleSCC` diagnoses every function in the SCC, computes one cyclic path, trims the path to the actual loop, emits a note at the cycle entry, then notes each call expression frame and the point where the cycle returns to the start.

## Dependencies
Depends on clang AST matchers, `ASTContext`, Clang analysis call graph, and LLVM SCC iteration.

## Integration Points
Registered as `misc-no-recursion`; all work happens from a translation-unit matcher.

## Risks
Call graph precision controls both misses and false positives. The example cycle is not guaranteed to be shortest and only one loop is explained even when an SCC contains several.

## Test/Build Signals
Tests should cover direct recursion, mutual recursion, non-recursive call graphs, multiple cycles in one SCC, and diagnostic note locations for calls.
