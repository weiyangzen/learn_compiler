# Research: sources/llvm-project/clang/test/SemaOpenACC/wait-construct-ast.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/wait-construct-ast.cpp`
Purpose: AST dump test for standalone `#pragma acc wait`. Important symbols: `NormalFunc`, template `TemplFunc`, `HasInt`; covers plain wait lists, `devnum`, `queues`, `async`, `if`, and dependent construction expressions. Dependencies: `-ast-dump`, `FileCheck`, PCH. Integration role: verifies `OpenACCWaitConstruct` stores wait operands and optional async/if clauses with correct dependent/instantiated forms. Risks: formatting of `<<<NULL>>` sentinel and unresolved construct nodes is brittle. Study notes: the file is especially useful for understanding how `devnum:...:queues:...` is linearized in the AST.
