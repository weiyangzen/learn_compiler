# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestDeclVisitor.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestDeclVisitor.cpp`
Purpose: targeted RecursiveASTVisitor coverage for declarations. Key symbols: `VarDeclVisitor`, `ParmVarDeclVisitorForImplicitCode`, `NamedDeclVisitor`, and expectations around range-for vars, implicit copy parameters, template specializations, and friend recursion. Deps: `TestVisitor.h`. Role: ensures RAV reaches declarations introduced by language features and undefined specializations without infinite recursion. Risks/study notes: tests key regressions from historical mailing-list bugs; name/location formatting via `getNameForDiagnostic` is part of the asserted contract.
