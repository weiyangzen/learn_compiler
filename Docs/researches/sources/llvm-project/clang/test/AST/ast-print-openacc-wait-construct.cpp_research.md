# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-wait-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-wait-construct.cpp`
Minimal regression for standalone `#pragma acc wait`. It covers `if(...)`, `async`, queue lists, and `devnum` variants over simple operands; integration role is to ensure the dedicated wait directive prints consistently with the embedded wait clauses tested elsewhere.
