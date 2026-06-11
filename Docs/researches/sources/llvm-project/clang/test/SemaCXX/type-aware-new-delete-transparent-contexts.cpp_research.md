# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-transparent-contexts.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-transparent-contexts.cpp`
Purpose: ensures typed allocation declarations remain visible through transparent contexts such as `extern "C"`, `extern "C++"`, and exported module partitions. Important symbols: split-file sections `module_testing.cppm`, `testing.cpp`, `testing.inc`, macros `BEGIN_TRANSPARENT_DECL/END_TRANSPARENT_DECL`, and typed free operators for `int`. Dependencies/integration: uses `split-file`, module syntax, and ordinary TU include mode; marked `expected-no-diagnostics`. Risks/study notes: subtle name-lookup / declaration-context regression guard for the extension.
