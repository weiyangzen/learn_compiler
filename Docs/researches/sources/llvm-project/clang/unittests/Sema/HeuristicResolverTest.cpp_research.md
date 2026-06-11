# Research: sources/llvm-project/clang/unittests/Sema/HeuristicResolverTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/Sema/HeuristicResolverTest.cpp`
- Purpose: extensive regression suite for `clang::HeuristicResolver`, which resolves dependent names/calls/types in templated code heuristically.
- Important symbols: generic `expectResolution(...)` harness, `ResolveFnT`, matcher adapter utilities, and direct testing of resolver APIs such as `resolveMemberExpr`, `resolveDeclRefExpr`, `resolveDependentNameType`, `resolveNestedNameSpecifierToType`, `resolveTemplateSpecializationType`, `resolveCalleeOfCallExpr`, `resolveUsingValueDecl`, and `getFunctionProtoTypeLoc`.
- Dependencies/integration: relies on ASTMatchers, `buildASTFromCodeWithArgs`, and real AST nodes from C++23/C++20 parsing. It covers smart pointers, aliases, metafunctions, default template args, explicit object parameters, overloads, recursion/hang regressions, and parameter-name recovery from function pointer type locs.
- Risks/study notes: several tests intentionally document current limitations with empty expected results or no hard assertions beyond “does not hang”. This file is effectively the executable spec for heuristic dependent-name recovery.
