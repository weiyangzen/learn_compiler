# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector.c`
Purpose: Main positive codegen matrix for z13 vector builtins. Important symbols are the many volatile vector globals and grouped test functions; checks cover data movement, packing/unpacking, arithmetic, comparisons, string/search operations, 128-bit integer helpers, and FP operations, mapping each builtin to a specific `llvm.s390.*` or generic LLVM vector intrinsic. Integration role is broad builtin-to-IR contract coverage for SystemZ vector support. Risk/study note: because it is encyclopedic, it is best studied by builtin family rather than linearly.
