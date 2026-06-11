# Research: sources/llvm-project/clang/test/Analysis/diagnostics/plist-multi-file.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/plist-multi-file.c`
Caller half of a multi-file plist test. It includes a header-defined `foo` and invokes `foo(0)`, so the resulting plist must capture both caller and callee file information.
