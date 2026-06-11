# Research: sources/llvm-project/clang/test/Modules/Inputs/DebugNestedB.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/DebugNestedB.h`
Includes `DebugNestedA.h` and defines `C::run(AF&)` calling `af.f()`. Role is to reference typedef-instantiated template members across headers. Risk/study: ensures nested debug type/member resolution.
