# Research: sources/llvm-project/clang/test/SemaOpenACC/update-construct-ast.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/update-construct-ast.cpp`
Purpose: AST dump coverage for `#pragma acc update`. Important symbols: `Global`, `GlobalArray`, `NormalFunc`, template `TemplFunc`, `SomeStruct`; clauses exercised are `self/host/device`, `wait`, `async`, `if_present`, `if`, `device_type`, `dtype`. Dependencies: `-ast-dump`, `FileCheck`, PCH. Integration role: ensures `OpenACCUpdateConstruct` captures varlists, array sections, optional wait metadata (`queues`, `devnum`), and dependent expressions correctly. Risks: exact structure of wait-clause child lists is sensitive to AST refactors. Study notes: this file is the AST-side companion to the semantic restrictions in `update-construct.cpp`.
