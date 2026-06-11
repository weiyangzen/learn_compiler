# Research: sources/llvm-project/clang/test/CodeGen/ms-declspecs.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-declspecs.c`
Purpose: exercises MS `__declspec` handling for globals and functions. Key cases are `selectany` linkage/comdat (`x1`-`x4`), alignment (`u`), `naked`, `nothrow`, `noinline`, `noreturn`, and `noalias` call attributes. Integration role is attribute-to-IR mapping; risk is ABI-visible linkage/attribute mismatches.
