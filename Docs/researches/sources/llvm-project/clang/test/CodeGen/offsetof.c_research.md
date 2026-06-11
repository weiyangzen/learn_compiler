# Research: sources/llvm-project/clang/test/CodeGen/offsetof.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/offsetof.c`
Purpose: compile-only regression test for `__builtin_offsetof` with array subscripts and anonymous inline struct definitions.  
Important symbols/configuration: `struct sockaddr_un`, `test(int len)`, and `c()` using `__builtin_offsetof(struct {int b;}, b)`.  
Dependencies/integration: semantic handling of offsetof expressions with dependent-looking indices and unnamed record types.  
Risks/study notes: no FileCheck; success means “no crash / valid lowering.”
