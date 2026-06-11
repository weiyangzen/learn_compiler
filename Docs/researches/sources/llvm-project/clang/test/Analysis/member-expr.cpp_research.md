# Research: sources/llvm-project/clang/test/Analysis/member-expr.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/member-expr.cpp`
Purpose: exercises member-expression evaluation in the analyzer for enum access and pointer-to-member-function calls. Important symbols are `Foo::Bar` through value/ref/ptr member syntax and `(A().*mp_f)()` on a temporary `this`; integration role is checking semantic evaluation plus a past assertion/crash fix. Risk/study note: this is mostly CFG/ExprEngine stability coverage, not diagnostic coverage.
