# Research: sources/llvm-project/clang/test/CodeGen/2004-07-06-FunctionCast.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-07-06-FunctionCast.c`
Purpose: checks a function can be referenced and cast to `void` without use-site codegen issues. Key code is `(void)unused_func;`; integration is symbol reference only.
