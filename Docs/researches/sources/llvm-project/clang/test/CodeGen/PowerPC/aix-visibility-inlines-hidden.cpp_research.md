# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-visibility-inlines-hidden.cpp

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-visibility-inlines-hidden.cpp`
Purpose: tests `-fvisibility-inlines-hidden` on AIX and its interaction with `-mignore-xcoff-visibility`; important symbols are inline `f()` and pragma-hidden inline `foo()`, plus caller `bar()`, with checks that inline definitions become hidden unless XCOFF visibility is ignored; integration role is defining visibility on emitted linkonce_odr inline bodies; risk/study note: pragma-hidden `foo()` stays hidden even without the flag, so the file distinguishes flag-driven versus explicit visibility.
