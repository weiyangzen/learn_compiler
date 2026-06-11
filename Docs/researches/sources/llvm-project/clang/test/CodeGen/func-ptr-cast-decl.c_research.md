# Research: sources/llvm-project/clang/test/CodeGen/func-ptr-cast-decl.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/func-ptr-cast-decl.c`
Purpose: no-diagnostics regression for casting a function to an incompatible function-pointer type and calling it. Symbols are `q_sk_num`, typedef `fptr`, and function `a`. Dependencies are permissive C codegen around function-pointer reinterpretation; there is no IR content asserted. Integration role is “don’t reject or crash” for legacy C patterns.
