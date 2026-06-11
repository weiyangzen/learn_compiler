# Research: sources/llvm-project/clang/test/Analysis/diagnostics/plist-multi-file.h

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/plist-multi-file.h`
Callee half of the multi-file plist test. `foo(int *ptr)` immediately dereferences `ptr`, providing the header-side location that the plist emitter must preserve.
