# Research: sources/llvm-project/clang/test/DebugInfo/Generic/preferred_name.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/preferred_name.cpp`
Purpose: simpler preferred-name test across typedefs and alias templates, again split by LLDB vs GDB behavior. Important symbols are `Foo<T>`, `BarInt`, `BarDouble`, `Bar<short>`, `Bar<char>`, and locals of both canonical and alias types. Integration is debugger-tuning-sensitive type selection for local variable metadata; risk is alias-preference policy churn.
