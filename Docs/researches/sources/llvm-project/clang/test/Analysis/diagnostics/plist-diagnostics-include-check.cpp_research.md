# Research: sources/llvm-project/clang/test/Analysis/diagnostics/plist-diagnostics-include-check.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/plist-diagnostics-include-check.cpp`
Multi-file plist location test using a temporary `PlistCheckMacro()` followed by macro-included `.run();`. It exists to verify diagnostics survive through a `.def` include and still point at the correct cross-file expansion chain.
