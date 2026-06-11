# Research: sources/llvm-project/clang/test/DebugInfo/Generic/preferred_name-chain.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/preferred_name-chain.cpp`
Purpose: tests `[[clang::preferred_name]]` with chained typedef/alias templates and debugger-tuning-dependent behavior. Important symbols are `Foo<T>`, `BarInt` chain, alias templates `BarBase/BarTmp/Bar`, and locals `varInt/varChar/varFoo*`. Integration is type presentation policy: LLDB keeps typedef chains, GDB prefers canonical template types; risk is consumer-specific heuristics.
