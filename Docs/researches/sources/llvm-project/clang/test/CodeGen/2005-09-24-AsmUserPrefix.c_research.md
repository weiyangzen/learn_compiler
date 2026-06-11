# Research: sources/llvm-project/clang/test/CodeGen/2005-09-24-AsmUserPrefix.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-09-24-AsmUserPrefix.c`
Purpose: checks asm labels/user prefixes survive optimization/codegen without extra underscore form. Key symbol is `foo(void) __asm__("foo2");`; integration spans IR, `opt`, and `llc`.
