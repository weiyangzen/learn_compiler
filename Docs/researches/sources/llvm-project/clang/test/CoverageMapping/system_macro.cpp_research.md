# Research: sources/llvm-project/clang/test/CoverageMapping/system_macro.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/system_macro.cpp`
Purpose: validates coverage behavior for macros and templates defined in a system-header self-include, with system-header coverage toggled on/off. Important symbols are `Func`, `SomeType`, `SysTmpl`, `doSomething`, `main`, and `LL_W_SYS`/`LL_WOSYS` IR checks for profile globals. Study note: this combines source-level mapping assertions with IR instrumentation presence/absence.
