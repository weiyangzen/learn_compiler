# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/LoopConvertUtils.cpp

## Purpose
Implements utility visitors and helpers for `modernize-loop-convert`, especially usage verification, dependency detection, and generated variable naming.

## Important APIs/data structures
Implements `StmtAncestorASTVisitor`, `ComponentFinderASTVisitor`, `DependencyFinderASTVisitor`, `DeclFinderASTVisitor`, `ForLoopIndexUseVisitor`, and `VariableNamer`. Helper functions include `digThroughConstructorsConversions`, `areSameExpr`, `getDeclRef`, `areSameVariable`, array/subscript matching, dereference detection, alias-declaration detection, and bound matching for constant arrays.

## Control flow
Ancestor visitors build reverse parent and declaration maps. Component visitors record expressions a container depends on. Dependency visitors reject range expressions depending on variables declared inside the loop or removed by earlier conversions. `ForLoopIndexUseVisitor` traverses loop bodies, accepts known convertible usages (`arr[i]`, `container[i]`, `container.at(i)`, `*it`, `it->member`, lambda captures), records replacement ranges, and rejects unrecognized references to index/end variables. `VariableNamer` derives names from plural container names or falls back to the old index while checking keywords, macros, generated names, and declarations.

## Dependencies
Depends on clang recursive AST visitor, AST utilities, lexer, identifiers, lambda metadata, source manager, LLVM folding sets, APSInt, and `../utils/ASTUtils.h`.

## Integration points
`LoopConvertCheck.cpp` consumes all public helpers and visitor outputs to decide fix-it shape.

## Risks
AST parent tracking is approximate and source-sensitive. Missed usage patterns cause false negatives; incorrectly accepted uses can change semantics. Alias handling in conditions and for-init clauses requires special replacement ranges.

## Test/build signals
Tests should exercise visitor acceptance/rejection for subscript, dereference, `operator->`, `at`, lambda captures, aliases, nested loops, dependency on local variables, generated-name conflicts, and constant array bounds.
