# Research: sources/llvm-project/clang/include/clang/Sema/HeuristicResolver.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/HeuristicResolver.h`
- Purpose: non-standard, heuristic resolution of dependent names/types in templates, primarily for tooling/editor features rather than strict compilation semantics.
- Important symbols: `HeuristicResolver` exposes targeted resolution helpers for dependent member refs, decl refs, calls, unresolved using decls, dependent-name/template-specialization types, nested-name-specifiers, function pointer types, and general expression/type simplification.
- Dependencies/configuration: works on AST nodes (`CXXDependentScopeMemberExpr`, `DependentScopeDeclRefExpr`, `TemplateSpecializationType`, `FunctionProtoTypeLoc`, etc.) and only needs `ASTContext`.
- Integration role: provides a best-effort “pretend primary template rules apply” lookup layer likely used by clangd/indexing/navigation paths, not core Sema correctness.
- Risks: results are explicitly heuristic and may be wrong in the presence of specialization, ADL differences, overload sets, or complex dependent type transformations. Callers must not treat outputs as semantically authoritative.
- Study notes: this header is a clear boundary between compiler-correct lookup and tooling-oriented approximation.
