# Research: sources/llvm-project/clang/test/CodeGen/block-with-predefinedexpr.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/block-with-predefinedexpr.c`
Purpose: C analogue of predefined-expression handling inside nested blocks. The used global block `spd` contains an inner block that logs `__FUNCTION__`, and FileCheck ensures the generated constant and invoke function names match `spd_block_invoke_2`. Integration role: covers the C path for block-local predefined identifiers. Risk/study note: nested block numbering matters here.
