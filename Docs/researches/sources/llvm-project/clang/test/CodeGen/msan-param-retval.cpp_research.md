# Research: sources/llvm-project/clang/test/CodeGen/msan-param-retval.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msan-param-retval.cpp`
Purpose: C++ analogue of the previous test with mangled names and a missing-return case lowering to `unreachable`. Same integration focus: MemorySanitizer param/retval behavior versus `noundef` and eager checking. Risk is C/C++ frontend divergence in sanitizer contracts.
