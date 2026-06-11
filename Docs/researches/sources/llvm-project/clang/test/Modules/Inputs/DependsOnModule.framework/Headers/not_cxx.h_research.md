# Research: sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_cxx.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_cxx.h`
Declares `extern int template;`, intentionally awkward in C++. Role is ensuring non-C++ header constraints are respected. Risk/study: keyword collision is deliberate.
