# Research: sources/llvm-project/clang/test/CodeGen/builtin-constant-p.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-constant-p.c`
Purpose: large regression suite for `__builtin_constant_p` across locals, pointers, aggregates, arrays, functions, statement-expressions, inline calls, and macros. Important symbols include `test0`..`test15`, global constants `c`/`c_arr`, and macro `assign`; checks distinguish cases folded to `0`/`1` from those lowered via `llvm.is.constant.i32`. Integration role: defines Clang’s constant-evaluation boundary for this GCC-compatible builtin. Risk/study note: `__builtin_constant_p` does not evaluate side effects, as shown by `test15`.
