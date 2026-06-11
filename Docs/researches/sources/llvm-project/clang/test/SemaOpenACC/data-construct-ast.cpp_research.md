# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-ast.cpp`
Purpose: AST regression test for non-compute OpenACC constructs `data`, `enter data`, `exit data`, and `host_data`, including PCH replay. `NormalFunc` and `TemplFunc` verify construct nodes and simple clause attachments (`default`, `copyin`, `copyout`, `use_device`) in both generic and instantiated template contexts. Integration role: proves data-construct AST nodes exist and attach varlist/default clauses correctly. Risk: comments note some clause legality is incomplete elsewhere, so this is intentionally narrow AST coverage.
