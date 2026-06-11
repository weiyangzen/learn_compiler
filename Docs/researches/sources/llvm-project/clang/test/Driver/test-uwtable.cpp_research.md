# Research: sources/llvm-project/clang/test/Driver/test-uwtable.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/test-uwtable.cpp`
Purpose: codegen-level test for `uwtable` attribute emission differences across X86_64 and AArch64 on Darwin under `-fexceptions` vs `-fno-exceptions`. Important observables are IR function attributes and associated metadata values (`i32 2` vs `i32 1`); integration role is tying target defaults and exception policy to unwind-table emission. Risk: more semantic than `-###` tests, so backend attribute policy changes will surface here.
