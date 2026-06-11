# Research: sources/llvm-project/clang/test/CodeGen/arm64-be-hfa-vararg.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-be-hfa-vararg.c`
Purpose: checks variadic handling of a single-member HFA on big-endian AArch64. The only real symbol is `callee`, which pulls `struct { double a; }` from `va_list`; the checks show both register-save and memory-path advancement by 8 bytes, matching normal `double` alignment/size rather than some special HFA packing. Dependency is `stdarg.h`. Integration role: narrows a specific ABI rule for BE varargs classification of degenerate HFAs. Risk/study note: easy place for frontend/backend disagreement because “single-member HFA” sits between ordinary scalar and aggregate rules.
