# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/WalkAST.cpp

## Purpose
Traverses AST subtrees and reports symbol references relevant to include-cleaner.

## Important APIs/data structures
Defines internal `ASTWalker : RecursiveASTVisitor<ASTWalker>`, callback type `DeclCallback`, many `Visit*`/`Traverse*` handlers, and public `walkAST`.

## Control flow
`walkAST` constructs `ASTWalker` for a root declaration. The visitor reports canonical named declarations with `RefType` classifications for declarations, type locations, member expressions, constructors, overloads, templates, using declarations, concepts, operators, new/delete, initializer lists, and friend declarations.

## Dependencies
Depends on clang AST node/type APIs, `AnalysisInternal.h`, public types, LLVM casting and callbacks.

## Integration points
Feeds `walkUsed` and HTML reporting with symbol references discovered from main-file AST roots.

## Risks
AST coverage is incomplete by nature and heuristic for templates/member providers. Incorrect `RefType` can cause missing includes to be inserted or suppressed.

## Test/build signals
Include-cleaner unit tests and CLI tests exercise common AST reference cases; no-crash tests cover non-identifier operators.
