# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/InfiniteLoopCheck.cpp

## Purpose
Implements detection of loops whose condition variables are not changed by the loop body or by reachable callees, making the loop appear infinite. It also handles loops with conditions known to be constant true.

## Important APIs/Data Structures
Important helpers include custom no-return matchers, `isChanged`, `isVarPossiblyChanged`, `isAtLeastOneCondVarChanged`, `getCondVarNames`, `isKnownToHaveValue`, call-graph population, SCC overlap checks, static-local recursion detection, and condition-variable extraction. It uses bindings `loop-stmt`, `condition`, and `func`.

## Control Flow
`registerMatchers` matches `while`, `do`, and `for` loops with conditions in function bodies. `check` rejects loops that can exit via condition changes, known no-return calls, recursion through static condition variables, or other mutation evidence. It emits one diagnostic for constant/variable-free conditions and another listing condition variables that are never changed.

## Dependencies
Depends on `../utils/Aliasing.h`, `ASTContext`, `ASTMatchFinder`, `ExprMutationAnalyzer`, `CallGraph`, and `llvm::scc_iterator`. It relies on Clang's mutation and call graph analyses rather than only syntax.

## Integration Points
Integrated as a higher-cost AST analysis check. It connects match results to per-function call graph reasoning and clang-tidy diagnostics but has no fix-it because loop intent is semantic.

## Risks
Risks include conservative alias analysis, incomplete interprocedural reasoning, template or macro complexity, and deliberate infinite loops used as event loops. Static local and recursive cases are specially handled but still approximate.

## Test/Build Signals
Tests should cover loops where condition variables are changed locally, through references/pointers, through callees, through recursive SCCs, and never changed; also constant true loops, no-return calls, `for`/`while`/`do`, aliases, and static locals. Build signals include CallGraph and ExprMutationAnalyzer API compatibility.
