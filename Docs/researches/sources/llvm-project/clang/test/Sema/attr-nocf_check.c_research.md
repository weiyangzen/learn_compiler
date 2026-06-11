# Research: sources/llvm-project/clang/test/Sema/attr-nocf_check.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nocf_check.c`
Purpose: validates `nocf_check` in C under `-fcf-protection=branch`, including declaration/definition mismatch, function-pointer typing, and no-argument enforcement. Important symbols are `FuncPointerWithNoCfCheck`, `testNoCfCheck`, and `testNoCfCheckMismatch`; integration role is control-flow-protection typing, with main risk being silent type mismatches when attributed and unattributed function pointers mix.
