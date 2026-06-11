# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-varlist-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-varlist-ast.cpp`
Purpose: large AST regression suite for varlist-style compute clauses, replayed through PCH and with deprecated alias warnings disabled. `NormalUses`, `UnInstTempl`, `TemplUses`, `S`, and `STempl` check AST nodes for plain refs, array subscripts, array sections, NTTP substitutions, member expressions, `this`, modifiers on `copy*`/`create*` aliases, and `attach`/`deviceptr`. Integration role: this is the primary AST contract for how OpenACC varlists are represented across ordinary code, templates, and methods. Risk: extremely brittle but high-value for studying AST node choice and template substitution behavior.
