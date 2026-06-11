# Research: sources/llvm-project/clang/test/SemaTemplate/deduction-guide.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/deduction-guide.cpp`
Purpose: AST-dump-heavy validation of synthesized and instantiated deduction guides, including packs, alias templates, aggregates, constraints, inherited constructors, and template-template parameters.

- Configuration: C++2a `-verify -ast-dump -ast-dump-decl-types`, filtered through `FileCheck`.
- Important symbols: templates `A`..`G`, alias templates `AG/BG/AFoo`, namespaces `TTP`, `GH64625`, `GH60777`, `GH98592`, `GH122134`, `GH128691`, `GH132616_DeductionGuide`, `GH133132`, `GH141425`, `GH134613`.
- Dependencies: CTAD guide synthesis, AST printing, alias-guide transformation, aggregate deduction, requires-clause rewriting.
- Integration role: this is structural coverage: it checks not just deduced results but the exact AST shape and template arguments of implicit deduction guides.
- Risks: extremely implementation-coupled. Any AST representation change, even if semantically neutral, can break `FileCheck`.
- Study notes: best read by feature cluster. `GH60777`/`GH98592` show how requires clauses are carried into synthesized guides; `GH64625` shows aggregate guides for arrays and designated initializers; alias template sections show `__is_deducible` scaffolding.
