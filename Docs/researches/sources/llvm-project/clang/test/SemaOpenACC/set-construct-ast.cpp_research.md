# Research: sources/llvm-project/clang/test/SemaOpenACC/set-construct-ast.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/set-construct-ast.cpp`
Purpose: AST shape test for `#pragma acc set`. Important symbols/config: `NormalFunc`, `TemplFunc`, `SomeStruct`, `PCH_HELPER`; checks `default_async`, `device_num`, `device_type`, `if` clauses and dependent expressions. Dependencies: `-ast-dump | FileCheck`, plus PCH round-trip coverage. Integration role: ensures parser/Sema produce `OpenACCSetConstruct` nodes with the right clause children and substitution behavior in template instantiations. Risks: AST dump formatting is brittle across internal AST changes. Study notes: compare dependent `DependentScopeDeclRefExpr` forms with instantiated `DeclRefExpr`/conversion nodes.
